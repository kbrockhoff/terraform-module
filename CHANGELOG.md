# Changelog

## 0.1.0 (2026-12-26)


### ⚠ BREAKING CHANGES

* **deployer:** iam_role_arn, dns_suffix, policy_arn and policy_name are removed. Pass iam_role_name (e.g. module.cicd_role.role_name) and read policy_arns/policy_names.

### Features

* add create_alarm_sns_topic variable and update .github references ([ae1c21c](https://github.com/kbrockhoff/terraform-module/commit/ae1c21c2d42edb58039941eda9a4d632d521e05d))
* add GitHub Actions workflows for CI/CD ([ebfaa00](https://github.com/kbrockhoff/terraform-module/commit/ebfaa008e3528afe59d6851f933cb3c207e81e0e))
* add monitoring and alarm configuration variables ([aa0c796](https://github.com/kbrockhoff/terraform-module/commit/aa0c796a3e79ba2564c8745ce4dcb8a2d5ea14cc))
* **agents:** add terraform validation and test fixer agents ([f45cc57](https://github.com/kbrockhoff/terraform-module/commit/f45cc57515e050c1d79bed7c90d18358098c6d61))
* **deployer:** make deployer policies attachable to the cicdrole role ([ad9816a](https://github.com/kbrockhoff/terraform-module/commit/ad9816a1863a0462f5ac0915c6ae57be7d55f5c0))
* **encryption:** add KMS key management and SNS encryption ([0594e58](https://github.com/kbrockhoff/terraform-module/commit/0594e58c86050b90b545e00c22eab160cb78829c))
* enhance bootstrap module with environment-based OIDC and S3 backend policies ([0ec5ae9](https://github.com/kbrockhoff/terraform-module/commit/0ec5ae9477792d652b532da4cb7731992ec07de0))
* enhance pricing module with comprehensive cost estimation ([e16e3a6](https://github.com/kbrockhoff/terraform-module/commit/e16e3a6c997104d67d57b9a1d65f985db0ec06a9))
* extend name_prefix validation to support 2-24 characters ([051df84](https://github.com/kbrockhoff/terraform-module/commit/051df8419b90024de0f30fef5af2be8eee1aa70d))


### Bug Fixes

* add more error proofing ([b8d6a0e](https://github.com/kbrockhoff/terraform-module/commit/b8d6a0e090cb47fad1a2f7d54ca8d5854a59aea9))
* correct cron expression ([31e6332](https://github.com/kbrockhoff/terraform-module/commit/31e63325cd55fc0e2243970a3a93d63a1f781961))
* correct cron expression ([7bc3c12](https://github.com/kbrockhoff/terraform-module/commit/7bc3c12dcc9aab804222ff9007c49440ac11eba8))
* correct SNS service principal and resolve test constant issue ([ea4b19a](https://github.com/kbrockhoff/terraform-module/commit/ea4b19a2a50ba04e237ec3fdf5c0870958822e1c))
* correct typos and update version information ([ca02eae](https://github.com/kbrockhoff/terraform-module/commit/ca02eae3dc73415c7d023995f4e325c4416676a5))
* **cost-estimation:** price every region with validated lookups ([01c5610](https://github.com/kbrockhoff/terraform-module/commit/01c56101a52b1102475e442a9d7b3557eb7e0575))
* enable terratest in CI and update test assertions ([d37eddd](https://github.com/kbrockhoff/terraform-module/commit/d37eddd55f906c4d5c914352b0489aa80044fbbf))
* enhance AWS credential configuration in CI workflow ([143f353](https://github.com/kbrockhoff/terraform-module/commit/143f353fe862283a611b51110a216f69ccb5e740))
* github copilot review fixes ([7cdab70](https://github.com/kbrockhoff/terraform-module/commit/7cdab70a9004e52842a131c549aca45f1677c5af))
* **github:** correct ignore rules, docs links and CI found by template sync ([90460fb](https://github.com/kbrockhoff/terraform-module/commit/90460fb5d4ec5909d7084a3a818501c7015ca010))
* **github:** make issue templates module-neutral ([2f4fae8](https://github.com/kbrockhoff/terraform-module/commit/2f4fae8498daa5364c53feb26942f36000ca53fa))
* improve clarity of data_tags variable description and tag precedence ([3e2e84b](https://github.com/kbrockhoff/terraform-module/commit/3e2e84bf0b50fea9c3a197e56752387814a4fbba))
* improve Makefile destroy-examples output visibility ([8cef591](https://github.com/kbrockhoff/terraform-module/commit/8cef591ef3105e4a8e52ea0221ec037aead88748))
* remediation checkov errors ([75b54d2](https://github.com/kbrockhoff/terraform-module/commit/75b54d2ffdfc90624151c83e15c9b3108f5abed2))
* remediation gemini suggestions ([191f0a3](https://github.com/kbrockhoff/terraform-module/commit/191f0a31c02696dc00cd35437d90110062525615))
* remove unneeded version ([9691318](https://github.com/kbrockhoff/terraform-module/commit/96913180cc7dd20281fb036ed075e86053b6f766))
* update release-please action and add pricing module versions ([f813e75](https://github.com/kbrockhoff/terraform-module/commit/f813e7535bfc3ccb07af025bd670e28cb890d64e))
* update test assertion for disabled module ([3cad7fb](https://github.com/kbrockhoff/terraform-module/commit/3cad7fb99edb3043d6fbecbbefd729c7d2ff3460))
* use manifest config for release-please ([f6be9ba](https://github.com/kbrockhoff/terraform-module/commit/f6be9ba8e71f6704fee23bbe59fcec875ab1a52d))
* use manifest config for release-please ([0b0ed49](https://github.com/kbrockhoff/terraform-module/commit/0b0ed4907b4b684537ddd16523bb36b23ac2b70d))

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).
