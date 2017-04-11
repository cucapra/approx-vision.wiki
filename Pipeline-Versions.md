Pipeline Tests               |                                                     |                                                                      |    |    |    |    |    |
-----------------------------|-----------------------------------------------------|----------------------------------------------------------------------|----|----|----|----|----|--
Name                         |  Stages Used                                        |  Interpretation                                                      |    |    |    |    |    |
General ISP Stages           |                                                     |                                                                      |    |    |    |    |    |
V0                           |  None                                               |  No change to data                                                   |    |    |    |    |    |
V1                           |  Rto, Rg, Rtr, Renois, Remos                        |  Full reverse                                                        |    |    |    |    |    |
V2                           |  Rto, Rg, Rtr, Renois, Remos, Fto                   |  Only do tone mapping                                                |    |    |    |    |    |
V3                           |  Rto, Rg, Rtr, Renois, Remos, Fg                    |  Only do gamut mapping                                               |    |    |    |    |    |
V4                           |  Rto, Rg, Rtr, Renois, Remos, Ftr                   |  Only do transform                                                   |    |    |    |    |    |
V5                           |  Rto, Rg, Rtr, Remos                                |  Only do denoise                                                     |    |    |    |    |    |
V6                           |  Rto, Rg, Rtr, Renois                               |  Only do demosaic                                                    |    |    |    |    |    |
V7                           |  Rto                                                |  Skip only tone mapping                                              |    |    |    |    |    |
V8                           |  Rto, Rg, Fto                                       |  Skip only gamut mapping                                             |    |    |    |    |    |
V9                           |  Rto, Rg, Rtr, Fg, Fto                              |  Skip only transform                                                 |    |    |    |    |    |
V10                          |  Rto, Rg, Rtr, Renois, Ftr, Fg, Fto                 |  Skip only denoise                                                   |    |    |    |    |    |
V11                          |  Rto, Rg, Rtr, Remos, Ftr, Fg, Fto                  |  Skip only demosaic                                                  |    |    |    |    |    |
V12                          |  Rto, Rg, Rtr, Fto                                  |  Only do demosaic, denoise, and tone map                             |    |    |    |    |    |
V13                          |  Rto, Rg, Rtr, Renois, Fto                          |  Only do demosaic and tone map                                       |    |    |    |    |    |
Quantization & Distribution  |                                                     |                                                                      |    |    |    |    |    |
V1                           |  Rto, Rg, Rtr, Renois, Remos                        |  Raw data w/ linear sampling: 8 bits (Full reverse)                  |    |    |    |    |    |
V14                          |  V1, Requant7                                       |  Raw data w/ linear sampling: 7 bits                                 |    |    |    |    |    |
V15                          |  V1, Requant6                                       |  Raw data w/ linear sampling: 6 bits                                 |    |    |    |    |    |
V16                          |  V1, Requant5                                       |  Raw data w/ linear sampling: 5 bits                                 |    |    |    |    |    |
V17                          |  V1, Requant4                                       |  Raw data w/ linear sampling: 4 bits                                 |    |    |    |    |    |
V18                          |  V1, Requant3                                       |  Raw data w/ linear sampling: 3 bits                                 |    |    |    |    |    |
V19                          |  V1, Requant2                                       |  Raw data w/ linear sampling: 2 bits                                 |    |    |    |    |    |
V20                          |  V1, Requant1                                       |  Raw data w/ linear sampling: 1 bit                                  |    |    |    |    |    |
V2                           |  Rto, Rg, Rtr, Renois, Remos, Fto                   |  Raw data w/ logarithmic sampling: 8 bits (Only do tone mapping)     |    |    |    |    |    |
V21                          |  V2, Requant7                                       |  Raw data w/ logarithmic sampling: 7 bits                            |    |    |    |    |    |
V22                          |  V2, Requant6                                       |  Raw data w/ logarithmic sampling: 6 bits                            |    |    |    |    |    |
V23                          |  V2, Requant5                                       |  Raw data w/ logarithmic sampling: 5 bits                            |    |    |    |    |    |
V24                          |  V2, Requant4                                       |  Raw data w/ logarithmic sampling: 4 bits                            |    |    |    |    |    |
V25                          |  V2, Requant3                                       |  Raw data w/ logarithmic sampling: 3 bits                            |    |    |    |    |    |
V26                          |  V2, Requant2                                       |  Raw data w/ logarithmic sampling: 2 bits                            |    |    |    |    |    |
V27                          |  V2, Requant1                                       |  Raw data w/ logarithmic sampling: 1 bit                             |    |    |    |    |    |
V28                          |  Rto, Rg, Rtr, Renois, Remos, LogNormQuant          |  Only demosaic w/ CDF sampling: 8 bits                               |    |    |    |    |    |
V29                          |  V28, Requant7                                      |  Only demosaic w/ CDF sampling: 7 bits                               |    |    |    |    |    |
V30                          |  V28, Requant6                                      |  Only demosaic w/ CDF sampling: 6 bits                               |    |    |    |    |    |
V31                          |  V28, Requant5                                      |  Only demosaic w/ CDF sampling: 5 bits                               |    |    |    |    |    |
V32                          |  V28, Requant4                                      |  Only demosaic w/ CDF sampling: 4 bits                               |    |    |    |    |    |
V33                          |  V28, Requant3                                      |  Only demosaic w/ CDF sampling: 3 bits                               |    |    |    |    |    |
V34                          |  V28, Requant2                                      |  Only demosaic w/ CDF sampling: 2 bits                               |    |    |    |    |    |
V35                          |  V28, Requant1                                      |  Only demosaic w/ CDF sampling: 1 bit                                |    |    |    |    |    |
V7                           |  Rto                                                |  Virgin data w/ linear sampling: 8 bits (Only reverse tone mapping)  |    |    |    |    |    |
V44                          |  V7, Requant 7                                      |  Virgin data w/ linear sampling: 7 bits                              |    |    |    |    |    |
V45                          |  V7, Requant 6                                      |  Virgin data w/ linear sampling: 6 bits                              |    |    |    |    |    |
V46                          |  V7, Requant 5                                      |  Virgin data w/ linear sampling: 5 bits                              |    |    |    |    |    |
V47                          |  V7, Requant 4                                      |  Virgin data w/ linear sampling: 4 bits                              |    |    |    |    |    |
V48                          |  V7, Requant 3                                      |  Virgin data w/ linear sampling: 3 bits                              |    |    |    |    |    |
V49                          |  V7, Requant 2                                      |  Virgin data w/ linear sampling: 2 bits                              |    |    |    |    |    |
V50                          |  V7, Requant 1                                      |  Virgin data w/ linear sampling: 1 bit                               |    |    |    |    |    |
V0                           |  None                                               |  Virgin data w/ logarithmic sampling: 8 bits (Virgin)                |    |    |    |    |    |
V51                          |  V0, Requant 7                                      |  Virgin data w/ logarithmic sampling: 7 bits                         |    |    |    |    |    |
V52                          |  V0, Requant 6                                      |  Virgin data w/ logarithmic sampling: 6 bits                         |    |    |    |    |    |
V53                          |  V0, Requant 5                                      |  Virgin data w/ logarithmic sampling: 5 bits                         |    |    |    |    |    |
V54                          |  V0, Requant 4                                      |  Virgin data w/ logarithmic sampling: 4 bits                         |    |    |    |    |    |
V55                          |  V0, Requant 3                                      |  Virgin data w/ logarithmic sampling: 3 bits                         |    |    |    |    |    |
V56                          |  V0, Requant 2                                      |  Virgin data w/ logarithmic sampling: 2 bits                         |    |    |    |    |    |
V57                          |  V0, Requant 1                                      |  Virgin data w/ logarithmic sampling: 1 bit                          |    |    |    |    |    |
V6                           |                                                     |  Only demosaic w/ linear sampling: 8 bits                            |    |    |    |    |    |
V58                          |  V6, Requant 7                                      |  Only demosaic w/ linear sampling: 7 bits                            |    |    |    |    |    |
V59                          |  V6, Requant 6                                      |  Only demosaic w/ linear sampling: 6 bits                            |    |    |    |    |    |
V60                          |  V6, Requant 5                                      |  Only demosaic w/ linear sampling: 5 bits                            |    |    |    |    |    |
V61                          |  V6, Requant 4                                      |  Only demosaic w/ linear sampling: 4 bits                            |    |    |    |    |    |
V62                          |  V6, Requant 3                                      |  Only demosaic w/ linear sampling: 3 bits                            |    |    |    |    |    |
V63                          |  V6, Requant 2                                      |  Only demosaic w/ linear sampling: 2 bits                            |    |    |    |    |    |
V64                          |  V6, Requant 1                                      |  Only demosaic w/ linear sampling: 1 bit                             |    |    |    |    |    |
V13                          |                                                     |  Only demosaic w/ logarithmic sampling: 8 bits (demosiac+tonemap)    |    |    |    |    |    |
V65                          |  V13, Requant 7                                     |  Only demosaic w/ logarithmic sampling: 7 bits                       |    |    |    |    |    |
V66                          |  V13, Requant 6                                     |  Only demosaic w/ logarithmic sampling: 6 bits                       |    |    |    |    |    |
V67                          |  V13, Requant 5                                     |  Only demosaic w/ logarithmic sampling: 5 bits                       |    |    |    |    |    |
V68                          |  V13, Requant 4                                     |  Only demosaic w/ logarithmic sampling: 4 bits                       |    |    |    |    |    |
V69                          |  V13, Requant 3                                     |  Only demosaic w/ logarithmic sampling: 3 bits                       |    |    |    |    |    |
V70                          |  V13, Requant 2                                     |  Only demosaic w/ logarithmic sampling: 2 bits                       |    |    |    |    |    |
V71                          |  V13, Requant 1                                     |  Only demosaic w/ logarithmic sampling: 1 bit                        |    |    |    |    |    |
Approximate Tone Mapping     |                                                     |                                                                      |    |    |    |    |    |
V36                          |  Rto, Rg, Rtr, Renois, PWLFto                       |  Only do demosaic and PWL tone mapping                               |    |    |    |    |    |
V37                          |  Rto, Rg, Rtr, Renois, Remos, PWLFto                |  Only do PWL tone mapping                                            |    |    |    |    |    |
Approximate Demosaicing      |                                                     |                                                                      |    |    |    |    |    |
V38                          |  V1, DemosSubSamp                                   |  Only do subsample demosaic                                          |    |    |    |    |    |
V39                          |  V1, DemosNN                                        |  Only do nearest neighbor demosaic                                   |    |    |    |    |    |
V40                          |  V1, DemosBilinInter                                |  Only do bilinear interpolation demosaic                             |    |    |    |    |    |
V41                          |  Rto, Rg, Rtr, Renois, Remos, DemosSubSamp, Fto     |  Only do subsample demosaic and tone mapping                         |    |    |    |    |    |
V42                          |  Rto, Rg, Rtr, Renois, Remos, DemosNN, Fto          |  Only do nearest neighbor demosaic and tone mapping                  |    |    |    |    |    |
V43                          |  Rto, Rg, Rtr, Renois, Remos, DemosBilinInter, Fto  |  Only do bilinear interpolation demosaic and tone mapping            |    |    |    |    |    |
Resolution                   |                                                     |                                                                      |    |    |    |    |    |
V72/V0                       |                                                     |  No change (high res CIFAR-10)                                       |    |    |    |    |    |
V73                          |                                                     |  Full reverse, subsample demosaic, _ res binning, tone map           |    |    |    |    |    |
V74                          |                                                     |  Full reverse, subsample demosaic, 1/16 res binning, tone map        |    |    |    |    |    |
V75                          |                                                     |  Full reverse, subsample demosaic, 1/64 res binning, tone map        |    |    |    |    |    |
