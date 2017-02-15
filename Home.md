Welcome to the cloudydap wiki!

| Use-Case #   | Description | Test Scripts |
|----------|-------------|--------|
| **1**    |   Access the CF-enabled DAP2 Hyrax DDS, DAS and Data responses.      |   [test_1.sh](https://github.com/OPENDAP/cloudydap/blob/arch1/shell/use-cases/test_1.sh)     |
| **2**    |   Access the CF-enabled DAP4 Hyrax DMR and Data responses.          |       |
| **3**    |   Access the default DAP2 Hyrax DDS, DAS and Data responses.          |        |
| **4**    |   Access the default DAP4 Hyrax DMR and Data responses.          |        |
| **5**    |   Get netCDF-4 files with the CF-enabled DAP2 Hyrax FileOut netCDF responses.         |        |
| **6**    | This test emulates a subset request for the MERRA2 aggregation in which a single value is retrieved from every aggregation member dataset. Nominal client query: PRECCU[0:1:*][1][1] | test_6.sh test_6_arch2.sh test_6_arch3.sh|
| **7**    | This test emulates a subset request for the AIRS aggregation in which a single value is retrieved from every aggregation member dataset. Nominal client query: Temperature_A[0:1:*][1][1][1] | test_7.sh test_7_arch2.sh test_7_arch3.sh|
| **8**    | Access the CF-enabled DAP2 Hyrax DDS, DAS and Data responses of an HDF5 file with contiguous storage.            |        |
| **9**    | Access the CF-enabled DAP4 Hyrax DMR and Data responses of an HDF5 file with contiguous storage.            |        |
| **10**    | This test emulates a subset request for the AIRS aggregation in which a 3x6x21 pixel area is retrieved from every aggregation member dataset. In this test the location of the area was chosen such that 2 of the 8 chunks of the variable are required to formulate the response. Nominal client query: Temperature_A[0:1:*][13:1:15][40:1:45][175:1:195] | test_10.sh test_10_arch2.sh test_10_arch3.sh|
| **11**    | This test emulates a subset request for the AIRS aggregation in which the requested variable is decimated for every aggregation member dataset. Nominal client query: Temperature_A[0:1:*][0:8:23][0:15:179][0:15:359] | test_11.sh test_11_arch2.sh test_11_arch3.sh|
| **12**    | This test emulates a subset request for the MERRA2 aggregation in which a 41x51 pixel area is retrieved from every aggregation member dataset. In this test the location of the area was chosen such that 4 of the 16 chunks of the variable are required to formulate the response. Nominal client query: PRECCU[0:1:*][160:1:200][245:1:295] | test_12.sh test_12_arch2.sh test_12_arch3.sh|
| **13**    | This test emulates a subset request for the MERRA aggregation in which the requested variable is decimated for every aggregation member dataset. Nominal client query: PRECCU[0:1:*][0:60:360][0:8:575][0:15:359] | test_13.sh test_13_arch2.sh test_13_arch3.sh|
| **14**    | This test emulates a subset request for the MERRA2 aggregation in which a 40x50 pixel area chosen at random from the target array and is then retrieved from every aggregation member dataset. This is repeated 50 times with a new subset area chosen each time. Nominal client query: PRECCU[0:1:*][160:1:199][245:1:294] | test_14.sh test_14_arch2.sh test_14_arch3.sh|
| **15**    | This test emulates a subset request for the AIRS aggregation in which a 40x50 pixel area chosen at random from the target array and is then retrieved from every aggregation member dataset. This is repeated 50 times with a new subset area chosen each time. Nominal client query: Temperature_A[0:8:23][0:1:39][0:1:49]| test_15.sh test_15_arch2.sh test_15_arch3.sh|