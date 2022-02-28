## To convert .xdf to BIDS...  

The list of functions used for XDF to BIDS conversion are as follows :

- **bemobil_xdf2bids.m**  
  this is the main function that calls other configuration scripts below   
- **bemobil_bids_parsemarkers.m**  
  default function for processing the events 

Dependencies

- **[FieldTrip](https://github.com/fieldtrip/fieldtrip)**     
data2bids version from this repository is required. 

# How to use 

## Naming and organizing your files

Below is an example of unprocessed source data.

  .../
    0_source-data/
       vp_64/vp_64_stand.xdf
       vp_64/vp_64_walk.xdf
       vp_66/vp_66_stand.xdf
       vp_66/vp_66_walk.xdf

For importing each file, one would fill out configuration fields as follows :  

      cfg.filename   = '.../0_source-data/vp_64/vp_64.stand.xdf'; 
      cfg.task       = 'dual';
      cfg.session    = 'walk'; 

Below is what the files look like after conversion. Now the EEG and motion data that was in a single .xdf file are separated into different files in their own BIDS formats (metadata files omitted in this example). 

  .../
    1_BIDS-data/
        sub-064/ses-walk/eeg/sub-064_ses-walk_task-dual_eeg.eeg
        sub-064/ses-walk/motion/sub-064_ses-walk_task-dual_motion.tsv 
        sub-064/ses-stand/eeg/sub-064_ses-stand_task-dual_eeg.eeg
        sub-064/ses-stand/motion/sub-064_ses-stand_task-dual_motion.tsv

        sub-066/ses-walk/eeg/sub-066_ses-walk_task-dual_eeg.eeg
        sub-066/ses-walk/motion/sub-066_ses-walk_task-dual_motion.tsv
        sub-066/ses-stand/eeg/sub-066_ses-stand_task-dual_eeg.eeg
        sub-066/ses-stand/motion/sub-066_ses-stand_task-dua_motion.tsv

And then, if you later convert the unisession BIDS data to BeMoBIL compatible .set files, it will look like this (.fdt files omitted for brevity). Note that now there is an additional **merged_EEG.set** file per participant, that has both sessions merged. We are currently not providing the option to merge motion data across sessions, as there is typically a mismatch between the number of motion channels present in the data.

        2_raw-EEGLAB/
           vp_64/vp_64_walk_EEG.set  
           vp_64/vp_64_stand_EEG.set  
           vp_64/vp_64_walk_MOTION.set  
           vp_64/vp_64_stand_MOTION.set
           vp_64/vp_64_merged_EEG.set

           vp_66/vp_66_walk_EEG.set  
           vp_66/vp_66_stand_EEG.set  
           vp_66/vp_66_walk_MOTION.set  
           vp_66/vp_66_stand_MOTION.set 
           vp_66/vp_66_merged_EEG.set

***

## Usage 1. "Express", or "import-only"

    % configuration 
    %--------------------------------------------------------------------------
    %--------------------------------------------------------------------------
    bemobil_config.study_folder             = 'M:\8_Conferences\MoBI Workshop\data\';
    bemobil_config.filename_prefix          = 'vp_';
    bemobil_config.source_data_folder       = '0_surce-data\';
    bemobil_config.session_names            = {'walk'}; 
    bemobil_config.channel_locations_filename = [];

    % keywords for identifying motion streams to process
    bemobil_config.rigidbody_streams        = {'PhaseSpace_Rigid1','PhaseSpace_Rigid2', 'PhaseSpace_Rigid3', ...
                                            'PhaseSpace_Rigid4','PhaseSpace_Rigid5', 'PhaseSpace_Rigid6', ...
                                            'PhaseSpace_Rigid7','PhaseSpace_Rigid8', 'PhaseSpace_Rigid9'};

    bemobil_config.bids_eeg_keyword          = 'BrainVision';                 

    % custom function names - customization recommended for data sets that have
    %                         an 'unconventional' naming scheme for motion channels
    bemobil_config.bids_motionconvert_custom    = 'bids_motionconvert_mobiworkshop';
    bemobil_config.bids_parsemarkers_custom     = 'bids_parsemarkers_mobiworkshop';

    % numerical IDs 
    %--------------------------------------------------------------------------
    numericalIDs                            = [64,66,76,78]; 

    bemobil_xdf2bids(bemobil_config, numericalIDs)

***

## Usage 2. "Full BIDS" with metadata for data sharing 
### 1. Fill out the relevant fields in bemobil_config struct

Following is a detailed description of the example script 'example_bemobil_bids_xdf2bids.m' 
The first section writes the struct "bemobil_config" with some bids-specific fields.

    bemobil_config.study_folder             = 'M:\8_Conferences\MoBI Workshop\data\';
    bemobil_config.filename_prefix          = 'vp_';
    bemobil_config.source_data_folder       = '0_source-data\';
    bemobil_config.session_names            = {'walk'};  
    bemobil_config.rigidbody_streams        = {'PhaseSpace_Rigid1','PhaseSpace_Rigid2', 'PhaseSpace_Rigid3', ...
                                               'PhaseSpace_Rigid4','PhaseSpace_Rigid5', 'PhaseSpace_Rigid6', ...
                                               'PhaseSpace_Rigid7','PhaseSpace_Rigid8', 'PhaseSpace_Rigid9'};
    bemobil_config.channel_locations_filename = '_eloc.elc';                            

    % bids fields 
    bemobil_config.bids_data_folder         = '1_BIDS-data\';
    bemobil_config.bids_rbsessions          = true(1,numel(bemobil_config.rigidbody_streams));
    bemobil_config.bids_eeg_keyword         = {'BrainVision'}; 
    bemobil_config.bids_task_label          = 'walking';
    
    % custom function names - customization highly recommeded
    bemobil_config.bids_motionconvert_custom    = 'bids_motionconvert_mobiworkshop';
    bemobil_config.bids_parsemarkers_custom     = 'bids_parsemarkers_mobiworkshop';


The last two fields are needed when you want to operate on the motion or event data more closely and will be described later in section **Custom functions used for .xdf to BIDS conversion**. Custom functions are essential for sharing data with a full set of metadata and also for parsing events properly. Even when it works without custom functions, it is highly recommended that one looks at each default files (bemobil_bids_motionconvert.m, bemobil_bids_parsemarkers.m) to double check what happens. 
Some more detailed description of the four BIDS specific fields below.

       bemobil_config.bids_data_folder     = '1_BIDS-data\';  

type : STRING  
default value : '1_BIDS-data\'   
This is the folder in which all files are going to be written.
                                          
                                          
       bemobil_config.bids_rbsessions       = [1,1,1,1 ; 1,0,0,0];  

type : LOGICALS of size numel(filenames) X numel(rigidbody_streams)      
default value : LOGICAL ones of size numel(filenames) X numel(rigidbody_streams)       
This indicates which streams are included in repective recording sessions. For instance, in the example above, playerTransform might only be present in session 'VR', so the first row '1,1,1,1' means all rigidbody streams are present in 'VR' session but the '1,0,0,0' in the second row means only the first type of rigidbody is in session 'desktop'.
       
      
      bemobil_config.bids_eeg_keyword      = {'EEG'}; 
       
type : Cell  
default value : {'EEG'}  
A cell containing the keyword to be used to identify EEG stream.


       bemobil_config.bids_task_label      = 'walking';

type : STRING  
default value : 'defaulttask'  
Task label to be used in constructing bids filenames with no '_' or '-' character
  

### 2. Specify general information about the data set

The next step is to specify general metadata about the data set. Every data set in BIDS **must** include this information about the authors, institution, and the task. For details please refer to [BIDS page for modality agnostic files](https://bids-specification.readthedocs.io/en/stable/03-modality-agnostic-files.html).

    general_info = [];

    % root directory (where you want your bids data to be saved)
    general_info.bidsroot                                = fullfile(bemobil_config.study_folder, bemobil_config.bids_data_folder); 

    % required for dataset_description.json
    general_info.dataset_description.Name                = 'Walking task in the young and old';
    general_info.dataset_description.BIDSVersion         = 'unofficial extension';

    % optional for dataset_description.json
    general_info.dataset_description.License             = 'n/a';
    general_info.dataset_description.Authors             = 'JP & KG';
    general_info.dataset_description.Acknowledgements    = 'Acknowledgements here';
    general_info.dataset_description.Funding             = 'n/a';
    general_info.dataset_description.ReferencesAndLinks  = 'n/a';
    general_info.dataset_description.DatasetDOI          = 'n/a';

    % general information shared across modality specific json files 
    general_info.InstitutionName                         = 'Technische Universitaet zu Berlin';
    general_info.InstitutionalDepartmentName             = 'Biological Psychology and Neuroergonomics';
    general_info.InstitutionAddress                      = 'Strasse des 17. Juni 135, 10623, Berlin, Germany';
    general_info.TaskDescription                         = 'Participants walked repeatedly on a straight path.';
    general_info.task                                    = bemobil_config.bids_task_label;  


### 3. Specify eeg metadata   
    eeg_info.eeg.PowerLineFrequency                       = 50;                    
    eeg_info.eeg.EEGReference                            = 'FCz';  

### 4. Specify motion metadata    

    % data type and acquisition label   
    motion_info.acq                                     = 'PhS';  

    % motion specific fields in json  
    motion_info.motion.Manufacturer                     = 'PhaseSpace';  
    motion_info.motion.ManufacturersModelName           = 'Impulse X2';  
    motion_info.motion.RecordingType                    = 'continuous';  

### 5. Specify participant information  

Finally, participant information is **recommended** to be specified also following the description in [BIDS page for modality agnostic files](https://bids-specification.readthedocs.io/en/stable/03-modality-agnostic-files.html).

    % here describe the fields in the participant file
    % for numerical values  : 
    %       subject_info.fields.[insert your field name here].Description    = 'describe what the field contains';
    %       subject_info.fields.[insert your field name here].Unit           = 'write the unit of the quantity';
    % for values with discrete levels :
    %       subject_info.fields.[insert your field name here].Description    = 'describe what the field contains';
    %       subject_info.fields.[insert your field name here].Levels.[insert the name of the first level] = 'describe  what the level means';
    %       subject_info.fields.[insert your field name here].Levels.[insert the name of the Nth level]   = 'describe what the level means';
    %--------------------------------------------------------------------------
    subject_info.fields.age.Description          = 'age of the participant'; 
    subject_info.fields.age.Unit                 = 'years'; 
    subject_info.fields.sex.Description          = 'sex of the participant'; 
    subject_info.fields.sex.Levels.M             = 'male'; 
    subject_info.fields.sex.Levels.F             = 'female'; 
    subject_info.fields.group.Description        = 'experiment group';
    subject_info.fields.group.Levels.young       = 'younger participants under 40';
    subject_info.fields.group.Levels.old         = 'older participants over 65';
    subject_info.fields.handedness.Description    = 'handedness of the participant';
    subject_info.fields.handedness.Levels.R       = 'right-handed';
    subject_info.fields.handedness.Levels.L       = 'left-handed';

This part above is going to be used in writing a Json file for participant data. The role of the Json file is to describe the names and values of the variables that are considered to be "participant information". For generic fields such as age and sex, this kind of description may appear redundant, but the importance becomes obvious when we consider fields that are specific to the experiment, such as "group". Once you have identified and described all variables to be saved as participant information, you can start filling out the table below. 

    % names of the columns - 'nr' column is just the numerical IDs of subjects
    %                         do not change the name of this column 
    subject_info.cols = {'nr',   'age',  'sex',  'group',    'handedness'};
    subject_info.data = {64,     71,     'F',    'old',      'R' ; ...
                       66,     67,     'M',    'old',      'R' ; ...
                       76,     34,     'M',    'young',    'R' ; ...
                       78,     33,     'M',    'young',    'R' };

Note that the first column of this table is reserved for numerical IDs of the participants. It is then followed by the names of variables you have described in **subject_info.fields**.   


### 6. Convert  

Finally, you can now call function **bemobil_xdf2bids.m** with all of the structs above as inputs. If you skip the metadata, the first two inputs "bemobil_config" and "numericalIDs" will suffice.

        bemobil_xdf2bids(bemobil_config, numericalIDs, 'general_metadata', general_info, 'motion_metadata', motion_info, 'eeg_metadata', eeg_info, 'participant_metadata', subject_info)



## Custom functions used for .xdf to BIDS conversion 

### 1. Motion conversion function 
This function can be replaced by custom mfiles. What it does is to figure out which streams are associated with which object and which channels are associated with which types of motion data (for instance, is that channel containing position x coordinates or y anlges in euler rotations). Motion data collected in BeMoBIL usually come in quaternions, which have to be converted to Euler angles.

- **bemobil_bids_motionconvert.m**  
  deafault function for processing the motion data (e.g., quat2eul conversion)
  
      motionOut = bemobil_bids_motionconvert(motionIn, objects, pi, si, di)
 
 This function takes inputs 'motionIn' (motion data directly read from the .xdf file), 'objects' (names of objects in 'bemobil_config.rigidbody_streams'), and then the three indices for participant, session, and datafile. The latter three indices are unused by default. They are there as inputs so one can take care of file-specific problems (e.g., misassigned trackers for some participants) here. The output 'motionOut' will now have correct entries in hdr.label, hdr.chantype, hdr.chanunit that will be used for constructing columns in channels.tsv.
 
     
        quaternionIndices = NaN(1,4); 
    
        for qi = 1:4
            quaternionIndices(qi) = find(strcmp(labelsPre, [objects{ni} '_quat_' quaternionComponents{qi}]));        
        end
    
        cartIndices = NaN(1,3); 
    
        for ci = 1:3
            cartIndices(ci) = find(strcmp(labelsPre, [objects{ni} '_rigid_' cartCoordinates{ci}]));
        end
        
Above is part of the default motionconvert function, demonstrating why it sometimes has to be customized. here the channels containing quaternion components are found by the labels of the channels in .xdf data. It assumes that the label has the format 'objectname_quat_x'. This may of course not be the case for all data sets which is why you might work on that part so that the right channel indices can be found. 
    
  
### 2. Marker processing 
The default function below deals with events. It does a bare minum processing on marker stream included in the .xdf file, namely replacing undefined durations with zeros and generate a generic events.json file. If you are not going to share the BIDS data, it is fine to leave it like this. But if you want to enable people to make sense out of your events and organize differen kinds of information as columns in the events.tsv file, use a custom function for parsing them as you convert data set to bids. 

- **bemobil_bids_parsemarkers.m**  
  deafault function for processing the events 

## Multi-session, multi-run cases

Some caution is required when the source .xdf files are split into multiple runs.  
At the moment, we consider these runs to be split parts of a continuous recording.  
So those run files in a single session will be first saved as different run files in BIDS but will be merged when you import from BIDS to .set using BeMoBIL tools. 


Entries in **bemobil_config.filenames** will search through the raw data directory of the participant and group together .xdf files with matching keyword in the name into one session. If there are multiple files in one session, they will be given separate 'run' numbers in the file name

         
The order of runs rely on incremental name sorting using the ["Nature Order File Sorting Tool"](https://www.mathworks.com/matlabcentral/fileexchange/47434-natural-order-filename-sort)
for example,

                   sub-1\sub-1_VNE1_VR_rec1.xdf
                   sub-1\sub-1_VNE1_VR_rec2.xdf
                   sub-1\sub-1_VNE1_VR_rec11.xdf
                   sub-1\sub-1_VNE1_desktop.xdf
                   
will be organized into

                   sub-001\ses-VR\sub-001_ses-VR_task-VNE1_run-1_eeg.bdf
                   sub-001\ses-VR\sub-001_ses-VR_task-VNE1_run-2_eeg.bdf
                   sub-001\ses-VR\sub-001_ses-VR_task-VNE1_run-11_eeg.bdf
                   sub-001\ses-desktop\sub-001_ses-desktop_task-VNE1_eeg.bdf
               
and then be merged into one .set file later (when you used bids2set) in that order (*'run-1, run-2, run-11'*), instead of (*'run-1, run-11, run-2'*).

This is why it is important to name the .xdf files correctly. You would not want the merged file to have random order.
This below is a bad example as the order is 1) not clear to human readers and 2) can be shuffled in the merged file

                   sub-1\sub-1_VNE1_VR_first.xdf  % don't do this!      
                   sub-1\sub-1_VNE1_VR_old1.xdf   % don't do this!
                   sub-1\sub-1_VNE1_VR_test.xdf   % don't do this!

## Selecting streams by other methods

To use these methods you would have to modify the scripts on your own. They are just briefly described here. 

- effective sampling rate 
You may also want to select streams using the range of effective sampling rate, if your stream names are tricky to work with.

- numerical indices of the stream
It is also possible to use numerical indices of the streams. However, this seems to differ from session to session. 

- automatic 
If you do NOT specify any stream, it will automatically assume that the stream of the highest sampling rate is eeg and will also try to import all other streams to be put in a single file. This might be fine if you only have EEG data in your .xdf file but complicates things downstream when you have more modalities. 

## For importing EEG only
If your data only contains EEG streams, simply set **bemobil_config.other_data_types = {}**. If this field is not created, the scripts automatically assume that your data contains EEG + Motion. 

## For other modalities than EEG and motion 

One can import them as type "generic physiological data (PHYSIO)". The is done by setting **bemobil_config.other_data_types = {'physio'}**. This can be used to import any continuous recordings. The metadata is minimal and the channel names will be saved in the resulting **_physio.json** file in field "Columns". Because it can deal with generic data types, it doesn't do any type-specific processing and relies heavily on channel labels in .xdf file. 

If you have both motion AND physio data,  **bemobil_config.other_data_types = {'physio', 'motion'}** is possible. Below is an example of conversion config for .xdf containing both motion and physio. Analogous to motion data, one can specify the stream keywords from the .xdf to indicate which streams are to be imported as physio (bemobil_config.physio_streams) and which streams are included in which sessions.  


    % example of data containing both motion and physio (force plate) data. There were 4 experimental sessions. 
    bemobil_config.other_data_types         = {'motion', 'physio'}; 

    % these streams should be processed as rigid body streams containing 3 dof position and 3 dof orientation data (e.g. derivatives and filters applied)
    bemobil_config.rigidbody_streams        = {'TrackerBlue','TrackerYellow', 'TrackerRed', ...
                                            'TrackerWhite','TrackerGreen'};
    bemobil_config.rigidbody_names          =  {'RightFoot', 'Hip', 'RightHand', ...
                                            'LeftHand', 'LeftFoot'}; 
    bemobil_config.rigidbody_anat           = {'right forefoot', 'hip', 'right back of the hand', ...
                                            'left back of the hand', 'left forefood'};                          
    bemobil_config.bids_rb_in_sessions      = [1,1,1,1,1; 1,1,1,1,1; 1,1,1,1,1; 0,0,0,0,0]; sessions                                        
                                      
    % physio data 
    bemobil_config.physio_streams           = {'ForcePlateData'};
    bemobil_config.bids_phys_in_sessions      = [1; 1; 1; 1]; sessions   
