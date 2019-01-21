h2. MuCS studies to determine stability of light yield:

h3. External references:
1. [Light yield with MuCS, preliminary studies by Aurelien LeBail](https://microboone-docdb.fnal.gov/cgi-bin/private/ShowDocument?docid=16810)
2. [First look at MuCS data with MCC9](https://microboone-docdb.fnal.gov/cgi-bin/private/ShowDocument?docid=18982)
3. [MuCS tools overview by Matt Bass](https://microboone-docdb.fnal.gov/cgi-bin/private/ShowDocument?docid=7070)

h3. LArSoft code:
The MuCS merger module, responsible for identifying MuCS tracks in the event and labeling them, can be found in the `ubreco` repository: [MuCSTrackTagger_module.cc](https://cdcvs.fnal.gov/redmine/projects/ubreco/repository/revisions/master/entry/ubreco/MuCS/MuCSTrackTagger_module.cc)

Obtaining PMT gains in LArSoft:
```c++
#include "larcore/Geometry/Geometry.h"
#include "larevt/CalibrationDBI/Interface/PmtGainService.h"
#include "larevt/CalibrationDBI/Interface/PmtGainProvider.h"
```