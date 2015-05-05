The output file parser allows the user to download parsed data from an assay machine output file in two separate formats. 

The first format is the more readable of the two and displays all label information for a well on a single row. This file format may be downloaded on the "Experiment" tab of the parser page by clicking the "download file import" button. The format is given in tab separated value (TSV) format. The first row is a column header row. The first two columns give the plate identifier/barcode and the well identifier on that plate. The default plate identifiers are "plate 1", "plate 2", ... if the user has not set any plate identifiers for the data import. The well identifiers are listed in row letter/column number format so that the well in plate row 2 and plate column 3 is listed as "B3". Then a column is listed for each of the well level features in the data import. The feature category name is listed in the header row for the column and the value for the well is listed on that well's row. Then two blank columns are given to separate the well level label values from those at the plate and experiment levels. These label values are then listed repeatedly in the the following columns giving the label value for each well that the value applies to. An example of this format is shown below for a output file showing a 384(16x24) well per plate, plate set.

    Plate/Barcode	Well	Rate	MSE	WellQC			protocol	author	run name	date	notebook
    plate 1	A1	19.484	0.0110	Good			HTS	Peter H	ABC 2006-10-19	19-Oct-2006	107640
    plate 1	A2	20.471	0.0032	Good			HTS	Peter H	ABC 2006-10-19	19-Oct-2006	107640
    plate 1	A3	21.666	0.0009	Good			HTS	Peter H	ABC 2006-10-19	19-Oct-2006	107640
    plate 1	A4	21.756	0.0005	Good			HTS	Peter H	ABC 2006-10-19	19-Oct-2006	107640
    plate 1	A5	22.390	0.0006	Good			HTS	Peter H	ABC 2006-10-19	19-Oct-2006	107640
    plate 1	A6	21.722	0.0008	Good			HTS	Peter H	ABC 2006-10-19	19-Oct-2006	107640
    plate 1	A7	23.330	0.0008	Good			HTS	Peter H	ABC 2006-10-19	19-Oct-2006	107640
    plate 1	A8	21.446	0.0007	Good			HTS	Peter H	ABC 2006-10-19	19-Oct-2006	107640
    plate 1	A9	22.273	0.0012	Good			HTS	Peter H	ABC 2006-10-19	19-Oct-2006	107640
    plate 1	A10	20.526	0.0011	Good			HTS	Peter H	ABC 2006-10-19	19-Oct-2006	107640
    plate 1	A11	22.253	0.0007	Good			HTS	Peter H	ABC 2006-10-19	19-Oct-2006	107640
    plate 1	A12	21.611	0.0007	Good			HTS	Peter H	ABC 2006-10-19	19-Oct-2006	107640
    plate 1	A13	22.108	0.0005	Good			HTS	Peter H	ABC 2006-10-19	19-Oct-2006	107640
    plate 1	A14	21.150	0.0006	Good			HTS	Peter H	ABC 2006-10-19	19-Oct-2006	107640
    plate 1	A15	20.261	0.0007	Good			HTS	Peter H	ABC 2006-10-19	19-Oct-2006	107640
    plate 1	A16	20.150	0.0013	Good			HTS	Peter H	ABC 2006-10-19	19-Oct-2006	107640
    plate 1	A17	22.633	0.0016	Good			HTS	Peter H	ABC 2006-10-19	19-Oct-2006	107640
    plate 1	A18	19.915	0.0006	Good			HTS	Peter H	ABC 2006-10-19	19-Oct-2006	107640
    plate 1	A19	20.774	0.0018	Good			HTS	Peter H	ABC 2006-10-19	19-Oct-2006	107640
    plate 1	A20	20.622	0.0015	Good			HTS	Peter H	ABC 2006-10-19	19-Oct-2006	107640
    plate 1	A21	22.574	0.0016	Good			HTS	Peter H	ABC 2006-10-19	19-Oct-2006	107640
    plate 1	A22	20.603	0.0013	Good			HTS	Peter H	ABC 2006-10-19	19-Oct-2006	107640
    plate 1	A23	22.298	0.0014	Good			HTS	Peter H	ABC 2006-10-19	19-Oct-2006	107640
    plate 1	A24	20.618	0.0019	Good			HTS	Peter H	ABC 2006-10-19	19-Oct-2006	107640
    plate 1	B1	18.346	0.0021	Good			HTS	Peter H	ABC 2006-10-19	19-Oct-2006	107640
    plate 1	B2	19.982	0.0008	Good			HTS	Peter H	ABC 2006-10-19	19-Oct-2006	107640
    plate 1	B3	15.679	0.0017	Good			HTS	Peter H	ABC 2006-10-19	19-Oct-2006	107640
    plate 1	B4	19.251	0.0008	Good			HTS	Peter H	ABC 2006-10-19	19-Oct-2006	107640
    ...
    plate 1	P19	19.418	0.0006	Good			HTS	Peter H	ABC 2006-10-19	19-Oct-2006	107640
    plate 1	P20	21.322	0.0005	Good			HTS	Peter H	ABC 2006-10-19	19-Oct-2006	107640
    plate 1	P21	20.184	0.0011	Good			HTS	Peter H	ABC 2006-10-19	19-Oct-2006	107640
    plate 1	P22	21.122	0.0011	Good			HTS	Peter H	ABC 2006-10-19	19-Oct-2006	107640
    plate 1	P23	21.436	0.0004	Good			HTS	Peter H	ABC 2006-10-19	19-Oct-2006	107640
    plate 1	P24	21.685	0.0002	Good			HTS	Peter H	ABC 2006-10-19	19-Oct-2006	107640
    plate 2	A1	22.080	0.0002	Good			HTS	Peter H	ABC 2006-10-19	19-Oct-2006	107640
    plate 2	A2	20.471	0.0013	Good			HTS	Peter H	ABC 2006-10-19	19-Oct-2006	107640
    plate 2	A3	21.500	0.0003	Good			HTS	Peter H	ABC 2006-10-19	19-Oct-2006	107640
    plate 2	A4	20.409	0.0011	Good			HTS	Peter H	ABC 2006-10-19	19-Oct-2006	107640
    plate 2	A5	20.866	0.0003	Good			HTS	Peter H	ABC 2006-10-19	19-Oct-2006	107640
    plate 2	A6	21.297	0.0004	Good			HTS	Peter H	ABC 2006-10-19	19-Oct-2006	107640
    plate 2	A7	19.621	0.0005	Good			HTS	Peter H	ABC 2006-10-19	19-Oct-2006	107640
    plate 2	A8	22.392	0.0098	Good			HTS	Peter H	ABC 2006-10-19	19-Oct-2006	107640
    plate 2	A9	20.660	0.0003	Good			HTS	Peter H	ABC 2006-10-19	19-Oct-2006	107640
    plate 2	A10	19.057	0.0028	Good			HTS	Peter H	ABC 2006-10-19	19-Oct-2006	107640
    plate 2	A11	21.192	0.0019	Good			HTS	Peter H	ABC 2006-10-19	19-Oct-2006	107640
    plate 2	A12	18.173	0.0008	Good			HTS	Peter H	ABC 2006-10-19	19-Oct-2006	107640
    plate 2	A13	20.705	0.0023	Good			HTS	Peter H	ABC 2006-10-19	19-Oct-2006	107640
    plate 2	A14	18.403	0.0009	Good			HTS	Peter H	ABC 2006-10-19	19-Oct-2006	107640
    plate 2	A15	18.835	0.0006	Good			HTS	Peter H	ABC 2006-10-19	19-Oct-2006	107640
    plate 2	A16	18.474	0.0008	Good			HTS	Peter H	ABC 2006-10-19	19-Oct-2006	107640
    plate 2	A17	19.902	0.0016	Good			HTS	Peter H	ABC 2006-10-19	19-Oct-2006	107640
    plate 2	A18	17.473	0.0009	Good			HTS	Peter H	ABC 2006-10-19	19-Oct-2006	107640
    plate 2	A19	20.992	0.0003	Good			HTS	Peter H	ABC 2006-10-19	19-Oct-2006	107640
    plate 2	A20	17.532	0.0010	Good			HTS	Peter H	ABC 2006-10-19	19-Oct-2006	107640
    plate 2	A21	20.853	0.0004	Good			HTS	Peter H	ABC 2006-10-19	19-Oct-2006	107640
    plate 2	A22	18.342	0.0012	Good			HTS	Peter H	ABC 2006-10-19	19-Oct-2006	107640
    plate 2	A23	20.195	0.0006	Good			HTS	Peter H	ABC 2006-10-19	19-Oct-2006	107640
    plate 2	A24	19.044	0.0010	Good			HTS	Peter H	ABC 2006-10-19	19-Oct-2006	107640
    plate 2	B1	21.243	0.0006	Good			HTS	Peter H	ABC 2006-10-19	19-Oct-2006	107640
    plate 2	B2	19.341	0.0006	Good			HTS	Peter H	ABC 2006-10-19	19-Oct-2006	107640
    ...    

The second download file format is used to support parallel projects in plate assay result management and analysis. This second format is know as the "inter-group" format. The parsed output file data may be downloaded in this format by clicking the "download inter-group data format" button on the "experiment" tab. This file is given in comma separated value (CSV) format. There is no header row in this format. Each row in this format represents a single label value for a single well. The first column gives the well row index on the plate (starting at 0). The second column gives the well column index on the plate (starting at 0). The third column gives the label category name. The final column (the 4th) gives the label value for this well and label category. Values for different plates are separated by a single blank row. An example of this format is shown below for the same output file showing a 384(16x24) well per plate, plate set, as that shown for the other format above.

    0 , 0 , Rate , 19.484
    0 , 0 , MSE , 0.0110
    0 , 0 , WellQC , Good
    0 , 0 , protocol , HTS
    0 , 0 , author , Peter H
    0 , 0 , run name , ABC 2006-10-19
    0 , 0 , date , 19-Oct-2006
    0 , 0 , notebook , 107640
    0 , 1 , Rate , 20.471
    0 , 1 , MSE , 0.0032
    0 , 1 , WellQC , Good
    0 , 1 , protocol , HTS
    0 , 1 , author , Peter H
    0 , 1 , run name , ABC 2006-10-19
    0 , 1 , date , 19-Oct-2006
    0 , 1 , notebook , 107640
    0 , 2 , Rate , 21.666
    0 , 2 , MSE , 0.0009
    0 , 2 , WellQC , Good
    0 , 2 , protocol , HTS
    0 , 2 , author , Peter H
    0 , 2 , run name , ABC 2006-10-19
    0 , 2 , date , 19-Oct-2006
    0 , 2 , notebook , 107640
    ...
    15 , 22 , Rate , 21.436
    15 , 22 , MSE , 0.0004
    15 , 22 , WellQC , Good
    15 , 22 , protocol , HTS
    15 , 22 , author , Peter H
    15 , 22 , run name , ABC 2006-10-19
    15 , 22 , date , 19-Oct-2006
    15 , 22 , notebook , 107640
    15 , 23 , Rate , 21.685
    15 , 23 , MSE , 0.0002
    15 , 23 , WellQC , Good
    15 , 23 , protocol , HTS
    15 , 23 , author , Peter H
    15 , 23 , run name , ABC 2006-10-19
    15 , 23 , date , 19-Oct-2006
    15 , 23 , notebook , 107640
     ,  ,  ,                  
    0 , 0 , Rate , 22.080
    0 , 0 , MSE , 0.0002
    0 , 0 , WellQC , Good
    0 , 0 , protocol , HTS
    0 , 0 , author , Peter H
    0 , 0 , run name , ABC 2006-10-19
    0 , 0 , date , 19-Oct-2006
    0 , 0 , notebook , 107640
    0 , 1 , Rate , 20.471
    0 , 1 , MSE , 0.0013
    0 , 1 , WellQC , Good
    0 , 1 , protocol , HTS
    0 , 1 , author , Peter H
    0 , 1 , run name , ABC 2006-10-19
    0 , 1 , date , 19-Oct-2006
    0 , 1 , notebook , 107640
    0 , 2 , Rate , 21.500
    0 , 2 , MSE , 0.0003
    0 , 2 , WellQC , Good
    0 , 2 , protocol , HTS
    0 , 2 , author , Peter H
    0 , 2 , run name , ABC 2006-10-19
    0 , 2 , date , 19-Oct-2006
    0 , 2 , notebook , 107640
    ...