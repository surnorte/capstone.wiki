The output file parser allows the user to download parsed data from an assay machine output file in two separate formats. 

The first format is the more readable of the two and displays all label information for a well on a single row. This file format may be downloaded on the "Experiment" tab of the parser page by clicking the "download file import" button. The format is given in tab separated value (TSV) format. The first row is a column header row. The first two columns give the plate identifier/barcode and the well identifier on that plate. The default plate identifiers are "plate 1", "plate 2", ... if the user has not set any plate identifiers for the data import. The well identifiers are listed in row letter/column number format so that the well in plate row 2 and plate column 3 is listed as "B3". Then a column is listed for each of the well level features in the data import. The feature category name is listed in the header row for the column and the value for the well is listed on that well's row. Then two blank columns are given to separate the well level label values from those at the plate and experiment levels. These label values are then listed repeatedly in the the following columns giving the label value for each well that the value applies to. An example of this format is shown below.

    Plate/Barcode    Well    green light    barcode    temp
    10293	A1	this			048959	22.7
    10293	A2	file			048959	22.7
    10293	A3	is			048959	22.7
    10293	A4	different			048959	22.7
    10293	A5	1.0982			048959	22.7
    10293	A6	1.1037			048959	22.7
    10293	A7	1.106			048959	22.7
    10293	A8	1.2517			048959	22.7
    10293	A9	0.8485			048959	22.7
    10293	A10	1.0763			048959	22.7
    10293	A11	1.0815			048959	22.7
    10293	A12	1.1526			048959	22.7
    10293	A13	1.0988			048959	22.7
    10293	A14	1.1578			048959	22.7
    10293	A15	1.2634			048959	22.7
    10293	A16	1.1318			048959	22.7
    10293	A17	1.2446			048959	22.7
    10293	A18	1.55			048959	22.7
    10293	A19	1.169			048959	22.7
    10293	A20	1.187			048959	22.7
    10293	A21	1.1192			048959	22.7
    10293	A22	1.0968			048959	22.7
    10293	A23	1.1472			048959	22.7
    10293	A24	1.9733			048959	22.7
    10293	B1	1.1434			048959	22.7
    10293	B2	1.1577			048959	22.7
    10293	B3	1.1312			048959	22.7
    10293	B4	1.1884			048959	22.7
    10293	B5	1.1426			048959	22.7
    10293	B6	1.1021			048959	22.7
    10293	B7	1.1397			048959	22.7
    ...
    10293	P23	1.2618			048959	22.7
    10293	P24	1.184			048959	22.7
    3321	A1	1.0886			949583	23.5
    3321	A2	1.014			949583	23.5
    3321	A3	0.9948			949583	23.5
    3321	A4	1.0053			949583	23.5
    3321	A5	1.045			949583	23.5
    3321	A6	1.0224			949583	23.5
    3321	A7	1.0682			949583	23.5
    3321	A8	0.9864			949583	23.5
    3321	A9	1.0379			949583	23.5
    3321	A10	1.0227			949583	23.5
    3321	A11	0.9941			949583	23.5
    3321	A12	1.1105			949583	23.5
    3321	A13	2.4268			949583	23.5
    3321	A14	1.3559			949583	23.5
    3321	A15	1.0228			949583	23.5
    3321	A16	1.1108			949583	23.5
    3321	A17	1.2862			949583	23.5
    3321	A18	1.2338			949583	23.5
    3321	A19	1.4374			949583	23.5
    3321	A20	1.3049			949583	23.5
    3321	A21	2.4964			949583	23.5
    3321	A22	1.1159			949583	23.5
    ...

The second download file format is used to support parallel projects in plate assay result management and analysis. This second format is know as the "inter-group" format. The parsed output file data may be downloaded in this format by clicking the "download inter-group data format" button on the "experiment" tab. This file is given in comma separated value (CSV) format. There is no header row in this format. Each row in this format represents a single label value for a single well. The first column gives the well row index on the plate (starting at 0). The second column gives the well column index on the plate (starting at 0). The third column gives the label category name. The final column (the 4th) gives the label value for this well and label category. Values for different plates are separated by a single blank row. 