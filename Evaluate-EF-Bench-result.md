```sh
evaluate_ef::goldilocks::evaluate_1K
                        time:   [2.4631 µs 2.4650 µs 2.4671 µs]
Found 6 outliers among 100 measurements (6.00%)
  6 (6.00%) high severe

evaluate_ef::goldilocks::evaluate_16K
                        time:   [39.187 µs 39.436 µs 39.748 µs]
Found 9 outliers among 100 measurements (9.00%)
  3 (3.00%) high mild
  6 (6.00%) high severe

evaluate_ef::goldilocks::evaluate_64K
                        time:   [326.77 µs 345.27 µs 361.88 µs]
Found 10 outliers among 100 measurements (10.00%)
  10 (10.00%) low mild

Benchmarking evaluate_ef::goldilocks::evaluate_256K: Warming up for 3.0000 s
Warning: Unable to complete 100 samples in 5.0s. You may wish to increase target time to 5.8s, enable flat sampling, or reduce sample count to 60.
evaluate_ef::goldilocks::evaluate_256K
                        time:   [1.1856 ms 1.2265 ms 1.2624 ms]

evaluate_ef::goldilocks::evaluate_1M
                        time:   [5.2085 ms 5.2802 ms 5.3473 ms]
Found 5 outliers among 100 measurements (5.00%)
  5 (5.00%) low mild


pairwise::goldilocks::evaluate_1K
                        time:   [65.254 µs 65.714 µs 66.142 µs]
Found 7 outliers among 100 measurements (7.00%)
  6 (6.00%) low mild
  1 (1.00%) high mild

pairwise::goldilocks::evaluate_16K
                        time:   [154.31 µs 155.77 µs 157.31 µs]
Found 13 outliers among 100 measurements (13.00%)
  5 (5.00%) low mild
  5 (5.00%) high mild
  3 (3.00%) high severe

pairwise::goldilocks::evaluate_64K
                        time:   [409.57 µs 434.55 µs 457.14 µs]
Found 21 outliers among 100 measurements (21.00%)
  5 (5.00%) low severe
  14 (14.00%) low mild
  2 (2.00%) high mild

Benchmarking pairwise::goldilocks::evaluate_256K: Warming up for 3.0000 s
Warning: Unable to complete 100 samples in 5.0s. You may wish to increase target time to 7.0s, enable flat sampling, or reduce sample count to 50.
pairwise::goldilocks::evaluate_256K
                        time:   [1.3829 ms 1.4076 ms 1.4296 ms]
Found 12 outliers among 100 measurements (12.00%)
  4 (4.00%) low severe
  5 (5.00%) high mild
  3 (3.00%) high severe

pairwise::goldilocks::evaluate_1M
                        time:   [5.2788 ms 5.3463 ms 5.4162 ms]
Found 3 outliers among 100 measurements (3.00%)
  3 (3.00%) high mild
```