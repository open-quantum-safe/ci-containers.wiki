This page describes the tested configurations of OQS and the derived projects.

# OQS
| OS         | Compiler |nist-branch | master    | Tested by | Date       | Comments |
|------------|----------|------------|-----------|-----------|------------|----------|
| Windows 10 | VS 2017  | n/a        | 0.1.0 RC3 | Christian | 2018-11-09 | PASS         |
| Ubuntu18.04.1 LTS | gcc v5 | 0.1.0 RC2 | 0.1.0 RC3 | Christian | 2018-11-09 | PASS         |

# OpenSSL
Results of running the OpenSSL [integration test script](https://github.com/open-quantum-safe/testing/tree/master/integration/oqs_openssl) for linux/mac, manual testing on Windows.

## 1.0.2
| OS         | Compiler |nist-branch | master    | Tested by | Date       | Comments |
|------------|----------|------------|-----------|-----------|------------|----------|
| Windows 10 | VS 2017  | n/a        | 0.1.0 RC3 | Christian | 2018-11-09 |    PASS      |
| Ubuntu18.04.1 LTS | gcc v5 | 0.1.0 RC2 | 0.1.0 RC2 | Christian | 2018-11-07 |          |
| Lubuntu 16.04.5 | gcc-5, 5.4.0 | 808e8bae | e4bce8b3 | Ben | 2018-11-08 | PASS |
| Lubuntu 14.04 | gcc-5 5.5.0 20171010 | 808e8bae68 | e4bce8b3ec | Ben | 2018-11-08 | PASS, runtime 10m50s |
| Lubuntu 18.04.1 | gcc-7 7.3.0 | 808e8bae68 | e4bce8b3ec | Ben |  2018-11-08 | PASS, runtime 11m37s |

## 1.1.1
| OS                | Compiler             | nist-branch | master    | Tested by | Date       | Comments |
|-------------------|----------------------|-------------|-----------|-----------|------------|----------|
| Windows 10        | VS 2017              | n/a         | 0.1.0 RC3 | Christian | 2018-11-09 |          |
| Ubuntu18.04.1 LTS | gcc v5               | 0.1.0 RC2   | 0.1.0 RC2 | Christian | 2018-11-07 |          |
| Ubuntu16.04       | gcc-7.3.0            | a873dc55    | e4bce8b3  | Eric      | 2018-11-07 |          |
| AL2               | gcc-7.3.1            | 808e8bae    | e4bce8b3  | Eric      | 2018-11-08 |          |
| Lubuntu 16.04.5   | gcc-5, 5.4.0         | 808e8bae    | e4bce8b3  | Ben       | 2018-11-08 | PASS     |
| Lubuntu 14.04     | gcc-5 5.5.0 20171010 | 808e8bae    | e4bce8b3  | Ben       | 2018-11-08 | PASS, runtime 10m50s |
| Lubuntu 18.04.1   | gcc-7 7.3.0          | 808e8bae    | e4bce8b3  | Ben       | 2018-11-08 | PASS, runtime 11m37s |

# OpenSSH

Results of running the OpenSSH [integration test script](https://github.com/open-quantum-safe/testing/tree/master/integration/oqs_openssh).

| OS              | Compiler             | nist-branch | master   | Tested by | Date       | Comments |
|-----------------|----------------------|-------------|----------|-----------|------------|----------|
| Ubuntu16.04     | gcc-7.3.0            | a873dc55    | e4bce8b3 | Eric      | 2018-11-07 |          |
| AL2             | gcc-7.3.1            | a873dc55    | e4bce8b3 | Eric      | 2018-11-07 |          |
| Lubuntu 16.04.5 | gcc-5, 5.4.0         | 808e8bae    | e4bce8b3 | Ben       | 2018-11-08 | PASS, runtime 6m21s |
| Lubuntu 14.04   | gcc-5 5.5.0 20171010 | 808e8bae    | e4bce8b3 | Ben       | 2018-11-08 | PASS, runtime 6m2s  |
| Lubuntu 18.04.1 | gcc-7 7.3.0          | 808e8bae    | e4bce8b3 | Ben       | 2018-11-08 | PASS, runtime 6m29s |