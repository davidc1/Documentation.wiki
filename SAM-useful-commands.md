[SAM user guide](https://cdcvs.fnal.gov/redmine/projects/sam/wiki/User_Guide_for_SAM).

[MicroBooNE metadata](https://microboone-docdb.fnal.gov/cgi-bin/private/RetrieveFile?docid=2414&filename=metadata.pdf&version=4).

Get metadata for a file:

    samweb get-metadata FILENAME

non-empty files:

    samweb create-definition NAME "defname : ORIGINAL and event_count > 0"

stride / limit / offset

    samweb create-definition NAME "defname : ORIGINAL with stride = XX"