Welcome to the cloudydap wiki!

| Use-Case #   | Description | Test Scripts |
|----------|-------------|--------|
| **1**    |             |        |
| **2**    |             |        |
| **3**    |             |        |
| **4**    |             |        |
| **5**    |             |        |
| **6**    | This test emulates a subset request for the MERRA2 aggregation in which a single value is retrieved from every aggregation member dataset. Nominal client query: PRECCU[0:1:*][1][1] | test_6.sh test_6_arch2.sh test_6_arch3.sh|
| **7**    | This test emulates a subset request for the AIRS aggregation in which a single value is retrieved from every aggregation member dataset. Nominal client query: Temperature_A[0:1:*][1][1][1] | test_7.sh test_7_arch2.sh test_7_arch3.sh|
| **8**    |             |        |
| **9**    |             |        |
| **10**    | This test emulates a subset request for the AIRS aggregation in which a 3x6x21 pixel area is retrieved from every aggregation member dataset. In this test the location of the area was chosen such that 2 of the 8 chunks of the variable are required to formulate the response. Nominal client query: Temperature_A[0:1:*][13:1:15][40:1:45][175:1:195] | test_10.sh test_10_arch2.sh test_10_arch3.sh|
| **11**    | This test emulates a subset request for the AIRS aggregation in which the requested variable is decimated for every aggregation member dataset. Nominal client query: Temperature_A[0:1:*][0:8:23][0:15:179][0:15:359] | test_11.sh test_11_arch2.sh test_11_arch3.sh|
| **12**    | This test emulates a subset request for the MERRA2 aggregation in which a 41x51 pixel area is retrieved from every aggregation member dataset. In this test the location of the area was chosen such that 4 of the 16 chunks of the variable are required to formulate the response. Nominal client query: PRECCU[0:1:*][160:1:200][245:1:295] | test_12.sh test_12_arch2.sh test_12_arch3.sh|
| **13**    | This test emulates a subset request for the MERRA aggregation in which the requested variable is decimated for every aggregation member dataset. Nominal client query: PRECCU[0:1:*][0:60:360][0:8:575][0:15:359] | test_13.sh test_13_arch2.sh test_13_arch3.sh|
