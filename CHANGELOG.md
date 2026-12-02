osl-acme CHANGELOG
==================
This file is used to list changes made in each version of the
osl-acme cookbook.

4.4.4 (2026-12-02)
------------------
- Use osl-git instead of the git cookbook

4.4.3 (2026-11-17)
------------------
- server: drop the ACME account key when Pebble starts

4.4.2 (2026-10-21)
------------------
- Leave the resolver pin to base

4.4.1 (2026-09-21)
------------------
- chef 19 update

4.4.0 (2026-07-24)
------------------
- Require acme cookbook 4.2.2 for OpenSSL 3.x compatibility

4.3.3 (2026-07-09)
------------------
- cinc: updated kitchen and dokken files

4.3.2 (2025-08-22)
------------------
- AlmaLinux 10 Support

4.3.1 (2024-08-26)
------------------
- Add support for AlmaLinux 9

4.3.0 (2024-06-26)
------------------
- Remove support for CentOS 7

4.2.2 (2024-04-03)
------------------
- Update test recipe utilizing postgresql

4.2.1 (2023-03-22)
------------------
- Add AlmaLinux 8 support

4.2.0 (2022-08-23)
------------------
- Replace base with osl-resources

4.1.0 (2022-02-17)
------------------
- Update cookbooks to Chef 17

4.0.0 (2021-08-23)
------------------
- Add acme_dns_server recipe

3.3.1 (2021-06-14)
------------------
- Enable Selinux Enforcing

3.3.0 (2021-04-06)
------------------
- update chef dependency to >= 16

3.2.2 (2021-02-22)
------------------
- Remove munin references to Berksfile

3.2.1 (2020-07-15)
------------------
- terrform compatibility

3.2.0 (2020-06-23)
------------------
- Chef 15 compatibility fixes

3.1.0 (2020-03-23)
------------------
- Add c8 compatibility 

3.0.1 (2019-12-10)
------------------
- Chef 14 post-migration fixes

3.0.0 (2019-11-04)
------------------
- Refactor server recipe to use Pebble server

2.2.0 (2019-10-17)
------------------
- Update upstream acme cookbook to ~> 4.1.1

2.1.0 (2019-08-26)
------------------
- Chef 14 compatability fixes

2.0.0 (2018-07-25)
------------------
- Chef 13 compatibility fixes

1.1.0 (2017-09-08)
------------------
- Increase remaining days until cert renewal to 32 from 30

1.0.0 (2017-06-26)
------------------
- Initial recipes

0.1.0
-----
- Initial release of osl-acme

