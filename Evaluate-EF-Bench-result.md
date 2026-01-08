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
```