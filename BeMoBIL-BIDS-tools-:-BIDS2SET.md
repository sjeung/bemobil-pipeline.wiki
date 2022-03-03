## To convert BIDS files to .set...  

Conversion of files formatted in BIDS to .set is a step that can be seen as the second part of the importing chain in the BeMoBIL pipeline, where the data is first saved as .xdf, converted to BIDS, and then to .set. Originally the importing process was designed to be a one step thing from .xdf to .set (via mobilab) so this addition may look like a redundant step. However, we see many benefits in including the BIDS stage as an official part of the pipeline and decided to push it forward. For one, it is great that it makes the user to think about and document all the important metadata accompanying the set. Another is that of course we now have can extend the use of the BIDS to .set conversion scripts to reading in MoBI data sets shared by other groups. Lastly, we can now share the data collected within the group with ease. 

- **bemobil_set2bids.m**    

Dependencies

- SCCN **bids-matlab-tools**     

## Example usage

        config                          = [];                                 % reset for each loop 
        config.bids_target_folder       = '...\1_BIDS-data';                  % required
        config.study_folder             = studyFolder;                           
        config.session_names            = sessionNames;
        config.raw_EEGLAB_data_folder   = '2_raw-EEGLAB-fullfiles';

        bemobil_bids2set(config)
   
