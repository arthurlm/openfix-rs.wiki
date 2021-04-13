Benchmark done on:
- CPU: Intel(R) Core(TM) i7-7700K CPU @ 4.20GHz
- OS: WSL2
- Kernel revision: 4.19.128-microsoft-standard
- rustc: 1.51

```
running 1 test
test bench_deserialize ... bench:       1,014 ns/iter (+/- 49)

test result: ok. 0 passed; 0 failed; 0 ignored; 1 measured; 0 filtered out; finished in 5.14s

     Running unittests (target/release/deps/serialize_empty_trailers-3d133c3f6544c944)

running 3 tests
test bench_serialize_full                     ... bench:         578 ns/iter (+/- 27)
test bench_serialize_no_envelope_empty_vec    ... bench:         608 ns/iter (+/- 137)
test bench_serialize_no_envelope_reserved_vec ... bench:         425 ns/iter (+/- 16)

test result: ok. 0 passed; 0 failed; 0 ignored; 3 measured; 0 filtered out; finished in 8.13s

     Running unittests (target/release/deps/openfix_spec_generator-ffcde3dfaef32a35)
```


