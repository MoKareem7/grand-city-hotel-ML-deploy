# Clustering results — City Hotel H2
## 1. Baseline comparison — Ward vs spherical GMM (5 clusters, shared space)

| model | representation | split | fitted_bookings | scored_bookings | dimensions | silhouette | model_space_silhouette | davies_bouldin | negative_silhouette_pct |
|---|---|---|---|---|---|---|---|---|---|
| Ward | no PCA | train | 5000 | 5000 | 24 | 0.1568 | 0.1568 | 1.6985 | 14.74 |
| Ward | no PCA | test | 5000 | 5000 | 24 | 0.1771 | 0.1771 | 1.5988 | 6.64 |
| Ward | PCA 90% | train | 5000 | 5000 | 8 | 0.1447 | 0.1671 | 1.7274 | 13.28 |
| Ward | PCA 90% | test | 5000 | 5000 | 8 | 0.1524 | 0.1701 | 1.6726 | 9.94 |
| GMM spherical | no PCA | train | 5000 | 5000 | 24 | 0.1238 | 0.1238 | 1.8002 | 17.18 |
| GMM spherical | no PCA | test | 5000 | 5000 | 24 | 0.0979 | 0.0979 | 1.7959 | 24.14 |
| GMM spherical | PCA 90% | train | 5000 | 5000 | 8 | 0.1228 | 0.1305 | 1.8817 | 18.32 |
| GMM spherical | PCA 90% | test | 5000 | 5000 | 8 | 0.1153 | 0.1217 | 1.9712 | 20.12 |

## 2. Baseline per-cluster silhouette and negative-silhouette counts

| model | representation | split | cluster | scored_bookings | silhouette | negative_bookings | negative_pct |
|---|---|---|---|---|---|---|---|
| Ward | no PCA | train | 0 | 2860 | 0.1791 | 329 | 11.5035 |
| Ward | no PCA | train | 1 | 549 | 0.0872 | 115 | 20.9472 |
| Ward | no PCA | train | 2 | 763 | 0.0776 | 227 | 29.751 |
| Ward | no PCA | train | 3 | 428 | 0.1751 | 26 | 6.0748 |
| Ward | no PCA | train | 4 | 400 | 0.2247 | 40 | 10 |
| Ward | no PCA | test | 0 | 2029 | 0.2283 | 0 | 0 |
| Ward | no PCA | test | 1 | 688 | 0.087 | 149 | 21.657 |
| Ward | no PCA | test | 2 | 768 | 0.1366 | 54 | 7.0312 |
| Ward | no PCA | test | 3 | 591 | 0.2055 | 3 | 0.5076 |
| Ward | no PCA | test | 4 | 924 | 0.1472 | 126 | 13.6364 |
| Ward | PCA 90% | train | 0 | 2064 | 0.1477 | 247 | 11.9671 |
| Ward | PCA 90% | train | 1 | 420 | 0.0451 | 161 | 38.3333 |
| Ward | PCA 90% | train | 2 | 697 | 0.0794 | 143 | 20.5165 |
| Ward | PCA 90% | train | 3 | 1334 | 0.1966 | 40 | 2.9985 |
| Ward | PCA 90% | train | 4 | 485 | 0.1688 | 73 | 15.0515 |
| Ward | PCA 90% | test | 0 | 1389 | 0.2155 | 4 | 0.288 |
| Ward | PCA 90% | test | 1 | 491 | 0.0707 | 145 | 29.5316 |
| Ward | PCA 90% | test | 2 | 722 | 0.1193 | 98 | 13.5734 |
| Ward | PCA 90% | test | 3 | 1396 | 0.1606 | 27 | 1.9341 |
| Ward | PCA 90% | test | 4 | 1002 | 0.1175 | 223 | 22.2555 |
| GMM spherical | no PCA | train | 0 | 1153 | 0.1905 | 0 | 0 |
| GMM spherical | no PCA | train | 1 | 1405 | 0.1724 | 28 | 1.9929 |
| GMM spherical | no PCA | train | 2 | 996 | -0.0446 | 618 | 62.0482 |
| GMM spherical | no PCA | train | 3 | 759 | 0.214 | 0 | 0 |
| GMM spherical | no PCA | train | 4 | 687 | 0.057 | 213 | 31.0044 |
| GMM spherical | no PCA | test | 0 | 974 | 0.2093 | 0 | 0 |
| GMM spherical | no PCA | test | 1 | 1336 | 0.1458 | 50 | 3.7425 |
| GMM spherical | no PCA | test | 2 | 1440 | -0.0494 | 911 | 63.2639 |
| GMM spherical | no PCA | test | 3 | 526 | 0.2117 | 0 | 0 |
| GMM spherical | no PCA | test | 4 | 724 | 0.0702 | 246 | 33.9779 |
| GMM spherical | PCA 90% | train | 0 | 534 | 0.3643 | 0 | 0 |
| GMM spherical | PCA 90% | train | 1 | 308 | -0.085 | 237 | 76.9481 |
| GMM spherical | PCA 90% | train | 2 | 614 | 0.1856 | 17 | 2.7687 |
| GMM spherical | PCA 90% | train | 3 | 2832 | 0.0694 | 621 | 21.928 |
| GMM spherical | PCA 90% | train | 4 | 712 | 0.1896 | 41 | 5.7584 |
| GMM spherical | PCA 90% | test | 0 | 343 | 0.3793 | 0 | 0 |
| GMM spherical | PCA 90% | test | 1 | 436 | -0.0994 | 340 | 77.9817 |
| GMM spherical | PCA 90% | test | 2 | 930 | 0.1566 | 55 | 5.914 |
| GMM spherical | PCA 90% | test | 3 | 2481 | 0.0928 | 482 | 19.4277 |
| GMM spherical | PCA 90% | test | 4 | 810 | 0.1405 | 129 | 15.9259 |

## 3. Baseline cluster profiles

| model | representation | split | cluster | count | percentage | LeadTime | TotalNights | TotalGuests | TotalOfSpecialRequests | HasWeekend_pct | HasFamily_pct | MarketSegment_mode | Meal_mode | ReservedRoomType_mode |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Ward | no PCA | train | 0 | 2860 | 57.2 | 26 | 2 | 2 | 0 | 46.1888 | 0.6993 | Online TA | BB | A |
| Ward | no PCA | train | 1 | 549 | 10.98 | 55 | 5 | 2 | 0 | 96.357 | 4.918 | Online TA | BB | A |
| Ward | no PCA | train | 2 | 763 | 15.26 | 60 | 3 | 2 | 2 | 67.6278 | 20.0524 | Online TA | BB | A |
| Ward | no PCA | train | 3 | 428 | 8.56 | 42 | 3 | 3 | 0 | 46.4953 | 57.4766 | Online TA | BB | A |
| Ward | no PCA | train | 4 | 400 | 8 | 215 | 3 | 2 | 0 | 54.25 | 2.75 | Online TA | BB | A |
| Ward | no PCA | test | 0 | 8131 | 40.5253 | 27 | 2 | 2 | 0 | 43.9552 | 0.4796 | Online TA | BB | A |
| Ward | no PCA | test | 1 | 2709 | 13.5018 | 77 | 6 | 2 | 0 | 97.5268 | 4.6512 | Online TA | BB | A |
| Ward | no PCA | test | 2 | 3239 | 16.1433 | 80 | 3 | 2 | 2 | 61.2843 | 15.0973 | Online TA | BB | A |
| Ward | no PCA | test | 3 | 2381 | 11.867 | 73 | 3 | 3 | 0 | 55.8589 | 52.247 | Online TA | BB | D |
| Ward | no PCA | test | 4 | 3604 | 17.9625 | 208.5 | 3 | 2 | 0 | 57.5749 | 5.2442 | Online TA | BB | A |
| Ward | PCA 90% | train | 0 | 2064 | 41.28 | 25 | 2 | 2 | 0 | 47.8682 | 0.4845 | Online TA | BB | A |
| Ward | PCA 90% | train | 1 | 420 | 8.4 | 64 | 7 | 2 | 0 | 99.7619 | 6.9048 | Online TA | BB | A |
| Ward | PCA 90% | train | 2 | 697 | 13.94 | 42 | 3 | 3 | 1 | 50.2152 | 53.2281 | Online TA | BB | A |
| Ward | PCA 90% | train | 3 | 1334 | 26.68 | 33 | 3 | 2 | 1 | 55.922 | 1.6492 | Online TA | BB | A |
| Ward | PCA 90% | train | 4 | 485 | 9.7 | 210 | 3 | 2 | 1 | 57.5258 | 5.1546 | Online TA | BB | A |
| Ward | PCA 90% | test | 0 | 5489 | 27.3575 | 28 | 2 | 2 | 0 | 46.074 | 0.3644 | Online TA | BB | A |
| Ward | PCA 90% | test | 1 | 1993 | 9.9332 | 91 | 7 | 2 | 0 | 99.1972 | 7.727 | Online TA | BB | A |
| Ward | PCA 90% | test | 2 | 2932 | 14.6132 | 69 | 3 | 3 | 1 | 56.3097 | 52.251 | Online TA | BB | D |
| Ward | PCA 90% | test | 3 | 5677 | 28.2945 | 41 | 3 | 2 | 1 | 54.6944 | 1.1626 | Online TA | BB | A |
| Ward | PCA 90% | test | 4 | 3973 | 19.8016 | 209 | 3 | 2 | 1 | 58.9982 | 7.9285 | Online TA | BB | A |
| GMM spherical | no PCA | train | 0 | 1153 | 23.06 | 35 | 3 | 2 | 0 | 53.5126 | 0.4337 | Online TA | BB | A |
| GMM spherical | no PCA | train | 1 | 1405 | 28.1 | 32 | 3 | 2 | 1 | 56.0142 | 1.21 | Online TA | BB | A |
| GMM spherical | no PCA | train | 2 | 996 | 19.92 | 172.5 | 4 | 2 | 0 | 74.498 | 6.3253 | Online TA | BB | A |
| GMM spherical | no PCA | train | 3 | 759 | 15.18 | 7 | 2 | 1 | 0 | 37.4177 | 0 | Online TA | BB | A |
| GMM spherical | no PCA | train | 4 | 687 | 13.74 | 43 | 3 | 3 | 1 | 51.2373 | 54.1485 | Online TA | BB | D |
| GMM spherical | no PCA | test | 0 | 3887 | 19.373 | 46 | 3 | 2 | 0 | 55.4412 | 0.5145 | Online TA | BB | A |
| GMM spherical | no PCA | test | 1 | 5420 | 27.0136 | 39 | 3 | 2 | 1 | 54.3173 | 0.7196 | Online TA | BB | A |
| GMM spherical | no PCA | test | 2 | 5713 | 28.4739 | 183 | 4 | 2 | 1 | 71.7837 | 8.5944 | Online TA | BB | A |
| GMM spherical | no PCA | test | 3 | 2050 | 10.2173 | 10 | 2 | 1 | 0 | 34.8293 | 0 | Online TA | BB | A |
| GMM spherical | no PCA | test | 4 | 2994 | 14.9222 | 67 | 3 | 3 | 1 | 56.513 | 51.336 | Online TA | BB | D |
| GMM spherical | PCA 90% | train | 0 | 534 | 10.68 | 5 | 1 | 1 | 0 | 28.2772 | 0 | Corporate | BB | A |
| GMM spherical | PCA 90% | train | 1 | 308 | 6.16 | 69.5 | 5 | 3 | 0 | 72.4026 | 56.4935 | Online TA | BB | F |
| GMM spherical | PCA 90% | train | 2 | 614 | 12.28 | 195.5 | 3 | 2 | 0 | 60.7492 | 5.5375 | Online TA | BB | A |
| GMM spherical | PCA 90% | train | 3 | 2832 | 56.64 | 35 | 3 | 2 | 0 | 56.8503 | 5.1554 | Online TA | BB | A |
| GMM spherical | PCA 90% | train | 4 | 712 | 14.24 | 40 | 3 | 2 | 2 | 59.691 | 14.4663 | Online TA | BB | A |
| GMM spherical | PCA 90% | test | 0 | 1333 | 6.6437 | 7 | 1 | 1 | 0 | 27.2318 | 0 | Corporate | BB | A |
| GMM spherical | PCA 90% | test | 1 | 1746 | 8.7022 | 125 | 5 | 3 | 1 | 75.315 | 55.2119 | Online TA | BB | F |
| GMM spherical | PCA 90% | test | 2 | 3628 | 18.0821 | 201 | 3 | 2 | 0 | 61.7696 | 7.0011 | Online TA | BB | A |
| GMM spherical | PCA 90% | test | 3 | 9927 | 49.4767 | 44 | 3 | 2 | 0 | 57.54 | 4.1906 | Online TA | BB | A |
| GMM spherical | PCA 90% | test | 4 | 3430 | 17.0953 | 66 | 3 | 2 | 2 | 57.5802 | 13.207 | Online TA | BB | A |

## 4. Baseline GMM convergence and membership

| model | representation | converged | iterations | covariance_directions_near_floor | covariance_directions | median_test_membership |
|---|---|---|---|---|---|---|
| GMM spherical | no PCA | True | 11 | 0 | 5 | 0.9999 |
| GMM spherical | PCA 90% | True | 12 | 0 | 5 | 0.9563 |

## 5. Baseline PCA dimensions

| inputs | components | variance_retained | first_two_variance |
|---|---|---|---|
| 24 | 8 | 0.9172 | 0.4517 |

## 6. Baseline train-vs-test assignment agreement (adjusted Rand)

| model | test_adjusted_rand |
|---|---|
| Ward | 0.5025 |
| GMM spherical | 0.2466 |

## 7. Tuned GMM scores (5 components, spherical)

| test_period | scoring_space | training_bookings | fit_seconds | test_bookings | scored_bookings | silhouette | davies_bouldin | tree_agreements | tree_disagreements | tree_agreement_pct | tree_macro_f1 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Jan-Apr 2017 | Original GMM mixed features | 33209 | 1.4052 | 8762 | 8762 | 0.3276 | 1.0722 | 8707 | 55 | 99.3723 | 0.9879 |
| May-Aug 2017 | Original GMM mixed features | 33209 | 1.4052 | 11302 | 11302 | 0.2843 | 1.1516 | 11111 | 191 | 98.31 | 0.9786 |
| Jan-Aug 2017 | Shared booking baseline | 33209 | 1.4052 | 20064 | 5000 | 0.1415 | 1.864 | 19818 | 246 | 98.7739 | 0.9821 |

## 8. Baseline vs tuned GMM — test, shared space, 5,000 bookings

| model | silhouette | davies_bouldin |
|---|---|---|
| Ward baseline · no PCA | 0.1771 | 1.5988 |
| GMM baseline · no PCA | 0.0979 | 1.7959 |
| Tuned GMM | 0.1415 | 1.864 |

## 9. Tuned GMM profiles — Jan–Aug 2017 test (20,064 bookings; borderline = top-two membership within 20 pp)

| cluster | profile | count | percentage | LeadTime | TotalNights | TotalGuests | TotalOfSpecialRequests | HasWeekend_pct | HasFamily_pct | ReservedRoomType_mode | canceled_bookings | cancellation_rate_pct | borderline_bookings | borderline_pct | tree_agreements | tree_disagreements | tree_agreement_pct |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 0 | Typical stay for two | 9005 | 44.8814 | 46 | 3 | 2 | 1 | 56.0466 | 0.7996 | A | 2802 | 31.116 | 114 | 1.266 | 8995 | 10 | 99.889 |
| 1 | Short-notice solo | 2828 | 14.0949 | 14 | 2 | 1 | 0 | 41.372 | 0 | A | 562 | 19.8727 | 9 | 0.3182 | 2811 | 17 | 99.3989 |
| 2 | Far-ahead booking | 3470 | 17.2947 | 214 | 3 | 2 | 1 | 58.0115 | 5.3314 | A | 1625 | 46.83 | 98 | 2.8242 | 3412 | 58 | 98.3285 |
| 3 | Larger party | 3313 | 16.5122 | 78 | 3 | 3 | 1 | 58.195 | 50.8301 | D | 1224 | 36.9454 | 17 | 0.5131 | 3238 | 75 | 97.7362 |
| 4 | Longer stay for two | 1448 | 7.2169 | 108 | 7 | 2 | 1 | 100 | 10.0829 | A | 619 | 42.7486 | 58 | 4.0055 | 1362 | 86 | 94.0608 |

## 10. Tuned GMM totals

| count | canceled_bookings | cancellation_rate_pct | borderline_bookings | borderline_pct | tree_agreements | tree_disagreements | tree_agreement_pct |
|---|---|---|---|---|---|---|---|
| 20064 | 6832 | 34.051 | 296 | 1.4753 | 19818 | 246 | 98.7739 |

## 11. Weekly Ward — baseline vs tuned (3 groups, 34 test weeks)

| model | season_weight | weeks | mae_30d | bias_30d | mae_14 | bias_14 | tree_test_weeks | tree_agreements | tree_agreement_pct |
|---|---|---|---|---|---|---|---|---|---|
| Ward baseline | 1 | 34 | 30.8676 | 13.3382 | 15.7206 | 5.6912 | 0 | 0 | — |
| Tuned Ward | 0.95 | 34 | 30.8676 | 13.3382 | 15.8529 | 6.0294 | 34 | 32 | 94.1176 |

## 12. Weekly Ward forecast error breakdown

| model | days_out | mae | signed_error | within_20 | over_40 | high | low | exact | largest_miss |
|---|---|---|---|---|---|---|---|---|---|
| Ward baseline | 30 | 30.8676 | 13.3382 | 12 | 12 | 21 | 13 | 0 | 79.5 |
| Ward baseline | 14 | 15.7206 | 5.6912 | 25 | 3 | 23 | 11 | 0 | 44.5 |
| Tuned Ward | 30 | 30.8676 | 13.3382 | 12 | 12 | 21 | 13 | 0 | 79.5 |
| Tuned Ward | 14 | 15.8529 | 6.0294 | 25 | 3 | 22 | 11 | 1 | 44.5 |

## 13. Tuned Ward group and subgroup profiles (76 training weeks)

| group | group_name | subgroup | weeks | historical_share_pct | typical_30 | typical_14 | typical_0 | typical_completed | typical_gain_to_14 | typical_gain_after_14 | typical_gain_after_30 | test_weeks | test_mae_14 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | Very quiet |  | 4 | 5.2632 | 52 | 46.5 | 37.5 | 40 | -4.5 | -7 | -11.5 | 0 | — |
| 2 | Builds up from a low count |  | 30 | 39.4737 | 83.5 | 115 | 172.5 | 239.5 | 32.5 | 112 | 169 | 9 | 18 |
| 2 | Builds up from a low count | 2.1 | 7 | 9.2105 | 39 | 48 | 116 | 154 | 7 | 111 | 113 | 0 | — |
| 2 | Builds up from a low count | 2.2 | 23 | 30.2632 | 97 | 136 | 239 | 296 | 36 | 119 | 170 | 9 | 18 |
| 3 | Busy early |  | 42 | 55.2632 | 279 | 314.5 | 347.5 | 387.5 | 29 | 74.5 | 114.5 | 25 | 15.08 |
| 3 | Busy early | 3.1 | 17 | 22.3684 | 268 | 313 | 346 | 386 | 48 | 75 | 119 | 1 | 0 |
| 3 | Busy early | 3.2 | 25 | 32.8947 | 286 | 316 | 348 | 388 | 23 | 74 | 101 | 24 | 15.7083 |

## 14. Tuned Ward tree agreement

| tree_agrees | test_weeks | share_pct | mae_30d | mae_14d |
|---|---|---|---|---|
| False | 2 | 5.8824 | 34.5 | 30.5 |
| True | 32 | 94.1176 | 30.6406 | 14.9375 |

## 15. Tuned Ward week-by-week test

| week | group | subgroup | tree_group | tree_agrees | active_30 | active_14 | actual | forecast | error | estimate_14 | error_14 | observed_gain_to_14 | typical_gain_to_14 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 2017-01-02 | 2 | 2.2 | 3 | False | 163 | 205 | 285 | 333 | 48 | 329.5 | 44.5 | 42 | 36.5 |
| 2017-01-09 | 2 | 2.2 | 3 | False | 89 | 130 | 238 | 259 | 21 | 254.5 | 16.5 | 41 | 36.5 |
| 2017-01-16 | 2 | 2.2 | 2 | True | 103 | 148 | 271 | 273 | 2 | 272.5 | 1.5 | 45 | 36.5 |
| 2017-01-23 | 2 | 2.2 | 2 | True | 103 | 128 | 247 | 273 | 26 | 252.5 | 5.5 | 25 | 36.5 |
| 2017-01-30 | 2 | 2.2 | 2 | True | 86 | 123 | 271 | 255 | -16 | 242 | -29 | 37 | 36 |
| 2017-02-06 | 2 | 2.2 | 2 | True | 122 | 177 | 316 | 291 | -25 | 296 | -20 | 55 | 36 |
| 2017-02-13 | 2 | 2.2 | 2 | True | 170 | 226 | 343 | 339 | -4 | 345 | 2 | 56 | 36 |
| 2017-02-20 | 2 | 2.2 | 2 | True | 145 | 215 | 369 | 314 | -55 | 334 | -35 | 70 | 36 |
| 2017-02-27 | 2 | 2.2 | 2 | True | 180 | 259 | 386 | 349 | -37 | 378 | -8 | 79 | 36 |
| 2017-03-06 | 3 | 3.1 | 3 | True | 238 | 281 | 356 | 352.5 | -3.5 | 356 | 0 | 43 | 48 |
| 2017-03-13 | 3 | 3.2 | 3 | True | 309 | 368 | 457 | 423.5 | -33.5 | 442 | -15 | 59 | 23 |
| 2017-03-20 | 3 | 3.2 | 3 | True | 256 | 299 | 364 | 370.5 | 6.5 | 373 | 9 | 43 | 23 |
| 2017-03-27 | 3 | 3.2 | 3 | True | 313 | 324 | 392 | 427.5 | 35.5 | 398 | 6 | 11 | 23 |
| 2017-04-03 | 3 | 3.2 | 3 | True | 346 | 348 | 396 | 460.5 | 64.5 | 422 | 26 | 2 | 23 |
| 2017-04-10 | 3 | 3.2 | 3 | True | 338 | 337 | 412 | 452.5 | 40.5 | 411 | -1 | -1 | 23 |
| 2017-04-17 | 3 | 3.2 | 3 | True | 306 | 307 | 341 | 420.5 | 79.5 | 381 | 40 | 1 | 23 |
| 2017-04-24 | 3 | 3.2 | 3 | True | 283 | 367 | 413 | 397.5 | -15.5 | 441 | 28 | 84 | 23 |
| 2017-05-01 | 3 | 3.2 | 3 | True | 344 | 367 | 447 | 458.5 | 11.5 | 441 | -6 | 23 | 23 |
| 2017-05-08 | 3 | 3.2 | 3 | True | 333 | 362 | 457 | 447.5 | -9.5 | 436 | -21 | 29 | 23 |
| 2017-05-15 | 3 | 3.2 | 3 | True | 307 | 373 | 446 | 421.5 | -24.5 | 447 | 1 | 66 | 23 |
| 2017-05-22 | 3 | 3.2 | 3 | True | 321 | 365 | 433 | 435.5 | 2.5 | 439 | 6 | 44 | 23 |
| 2017-05-29 | 3 | 3.2 | 3 | True | 289 | 327 | 420 | 403.5 | -16.5 | 401 | -19 | 38 | 23 |
| 2017-06-05 | 3 | 3.2 | 3 | True | 292 | 372 | 449 | 406.5 | -42.5 | 446 | -3 | 80 | 23 |
| 2017-06-12 | 3 | 3.2 | 3 | True | 326 | 360 | 393 | 440.5 | 47.5 | 434 | 41 | 34 | 23 |
| 2017-06-19 | 3 | 3.2 | 3 | True | 310 | 331 | 389 | 424.5 | 35.5 | 405 | 16 | 21 | 23 |
| 2017-06-26 | 3 | 3.2 | 3 | True | 324 | 362 | 432 | 438.5 | 6.5 | 436 | 4 | 38 | 23 |
| 2017-07-03 | 3 | 3.2 | 3 | True | 363 | 380 | 446 | 477.5 | 31.5 | 454 | 8 | 17 | 23 |
| 2017-07-10 | 3 | 3.2 | 3 | True | 317 | 363 | 447 | 431.5 | -15.5 | 437 | -10 | 46 | 23 |
| 2017-07-17 | 3 | 3.2 | 3 | True | 322 | 336 | 394 | 436.5 | 42.5 | 410 | 16 | 14 | 23 |
| 2017-07-24 | 3 | 3.2 | 3 | True | 365 | 378 | 410 | 479.5 | 69.5 | 452 | 42 | 13 | 23 |
| 2017-07-31 | 3 | 3.2 | 3 | True | 335 | 342 | 396 | 449.5 | 53.5 | 416 | 20 | 7 | 23 |
| 2017-08-07 | 3 | 3.2 | 3 | True | 318 | 325 | 388 | 432.5 | 44.5 | 399 | 11 | 7 | 23 |
| 2017-08-14 | 3 | 3.2 | 3 | True | 374 | 385 | 439 | 488.5 | 49.5 | 459 | 20 | 11 | 23 |
| 2017-08-21 | 3 | 3.2 | 3 | True | 290 | 305 | 371 | 404.5 | 33.5 | 379 | 8 | 15 | 23 |

