# Hyrax DMR++ Handler for Arch #2
This is the design for a Hyrax data format handler that reads data using the DMR++ metadata file for HDF5 data in the Amazon cloud.

## Design Assumptions
+ The BES can get the DMR++ files
+ It's clear to the BES how to get the granule that matches a given DMR++
+ The name and/or offset info in the DMR++ can be given to a HTTP Range GET directly.
+ This handlers only needs to build a DMR and can generate the needed stuff for a DAP2 response one way or another.
+ Simple code can parse the DMR++ to make a DMR in memory.