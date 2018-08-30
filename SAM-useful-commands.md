[SAM user guide](https://cdcvs.fnal.gov/redmine/projects/sam/wiki/User_Guide_for_SAM).

[MicroBooNE metadata](https://microboone-docdb.fnal.gov/cgi-bin/private/RetrieveFile?docid=2414&filename=metadata.pdf&version=4).

[SAMWebClient](https://cdcvs.fnal.gov/redmine/projects/sam-web-client/wiki).

Get metadata for a file:

    samweb get-metadata FILENAME

non-empty files:

    samweb create-definition NAME "defname : ORIGINAL and event_count > 0"

stride / limit / offset

    samweb create-definition NAME "defname : ORIGINAL with stride = XX"

How to find a file:

    samweb list-files "file_type data and file_format binary% and data_tier raw and run_number 5168.29"