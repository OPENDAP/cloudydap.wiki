# Use Case Name:

Access the CF-enabled DAP2 Hyrax DDS, DAS and Data responses of NASA sample HDF5 products stored at S3
# Scope:

Hyrax framework installed at Amazon cloud system(EC2+S3)
# Level:

sub-function
# Primary Actor:

A NASA Earth Science researcher who would like to access the HDF5 products stored in cloud via the Hyrax OPeNDAP server
# Stakeholders and Interests:

 General public who are interested in retrieving information of NASA HDF5 products via Hyrax,  NASA ESDIS and Raytheon BEDI2 project managers

# Preconditions:

*     Apache Tomcat is installed successfully at EC2  
*     Hyrax is also installed at Amazon EC2 successfully
*     All NASA sample HDF5 products are put at S3 successfully
*     A Hyrax server is installed at a non-cloud (i.e., local) Linux server and NASA sample HDF5 products should also be put under the non-cloud  (i.e., local) Linux server

Minimal Guarantee

For DAP2 under the configuration of the CF option of the HDF5 handler

     DDS and DAS output of one sample NASA HDF5 file from EC2+S3 are the same as those obtained from the Hyrax service on a non-cloud Linux server
     The binary output of DAP Data response (including both with and without expression constraint) from chosen variables of one sample NASA HDF5 file are the same as those obtained from the Hyrax service on a non-cloud Linux server

Success Guarantee

For DAP2 and DAP4 under the configuration of the CF option the HDF5 handler

    DDS, DAS output from all sample NASA HDF5 files from EC2+S3 are the same as those obtained from the Hyrax service on a non-cloud Linux server
    The binary output of DAP2 Data response (including both with and without expression constraint) from chosen variables of one sample NASA HDF5 file are the same as those obtained from the Hyrax service on a non-cloud Linux server
    DMR output from all sample NASA HDF5 files from EC2+S3 are the same as those obtained from the Hyrax service on a non-cloud Linux server
     The binary output of DAP2 Data response (including both with and without expression constraint) from chosen variables of one sample NASA HDF5 file are the same as those obtained from the Hyrax service on a non-cloud Linux server
     The time and the expense of a DAP response from cloud can be measured(fuzzy about this? Need to clarify).

Trigger

When a user checks the DAP responses from EC2+S3 with a curl script at a Linux or MacOS machine that serves as a client
