The following table lists all the gathered spa responses, the controller model and controller firmware version:
|Controller Model   | SV4       | SV3       | SVM1      | SVM2       | SV3        | SVM2       | SVM1       | SVM2       |  | Min   | Max   |
|-------------------|-----------|-----------|-----------|------------|------------|------------|------------|------------|--|-------|-------|
|Controller Firmware|V2.24.09.13|V3.28.07.14|V5.17.03.22| V6.18.08.10| V6.19.11.12| V6.21.04.21| V6.21.12.13| V6.23.11.07|  |       |       |
| R2                | 30        | 31        | 31        | 32         | 32         | 32         | 32         | 34         |  | 30    | 34    |
| R3                | 27        | 28        | 28        | 29         | 29         | 29         | 29         | 31         |  | 27    | 31    |
| R4                | 29        | 30        | 30        | 30         | 30         | 30         | 30         | 30         |  | 29    | 30    |
| R5                | 27        | 28        | 28        | 28         | 28         | 28         | 28         | 28         |  | 27    | 28    |
| R6                | 23        | 29        | 29        | 29         | 30         | 30         | 30         | 30         |  | 23    | 30    |
| R7                | 31        | 32        | 33        | 33         | 33         | 33         | 33         | 33         |  | 31    | 33    |
| R9                | 13        | 14        | 14        | 14         | 14         | 14         | 14         | 14         |  | 13    | 14    |
| RA                | 13        | 14        | 14        | 14         | 14         | 14         | 14         | 14         |  | 13    | 14    |
| RB                | 13        | 14        | 14        | 14         | 14         | 14         | 14         | 14         |  | 13    | 14    |
| RC                | 11        | 12        | 16        | 16         | 16         | 16         | 16         | 18         |  | 11    | 18    |
| RE                | 36        | 37        | 37        | 32         | 34         | 32         | 32         | 32         |  | 32    | 37    |
| RG                | 0         | 14        | 14        | 17         | 17         | 17         | 17         | 17         |  | 0     | 17    |
| **SUM**           | **253**   | **283**   | **288**   | **288**    | **285**    | **289**    | **289**    | **295**    |  |**283**|**295**|

It appears that as the firmware version increases, additional data fields are added. RC, and RE appear to be notable exceptions that have the registers decrease in number between V3/V5, and V6.

V2 software appears to have no RG fields.