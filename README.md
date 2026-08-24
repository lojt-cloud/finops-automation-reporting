# Lab M7.10 - FinOps Automation and Reporting

## What I Did
- Built three Lambda functions: `daily-cost-report`, `idle-resource-checker`, and `finops-weekly-digest`.
- Configured two EventBridge rules for automated scheduling: `finops-daily-cost-report` (daily, 8 AM UTC) and `finops-weekly-idle-check` (weekly, Mondays 9 AM UTC), plus a third for the digest (`finops-weekly-digest`, Mondays 10 AM UTC).
- Set up SNS topic `finops-daily-report` with email delivery, shared across all three functions.
- Created a shared IAM role (`FinOpsLambdaRole`) with Cost Explorer read, SNS publish, and EC2 describe permissions.

## Key Findings
- Daily/MTD spend: effectively $0.00 .This is a sandbox account with negligible real billing activity (small negative values seen in raw output, e.g. `-1.75e-08`, are floating-point rounding of sub-cent credits, not real costs).
- Idle resources: account was clean on first scan (0 findings across all three categories). 
Created a throwaway 1GB unattached EBS volume (`vol-09ee1a708fb360c30`, since deleted) to validate detection end-to-end. The checker correctly identified it (`unattached_volumes: 1`, `estimated_monthly_waste: $2.50`), and the weekly digest independently corroborated the same finding.
- Estimated monthly waste from idle resources at time of testing: $2.50 (from the deliberate test volume; $0.00 under normal steady-state).

## Architecture
- EventBridge (`finops-daily-cost-report`, `cron(0 8 * * ? *)`) → Lambda (`daily-cost-report`) → SNS (`finops-daily-report`) → Email
- EventBridge (`finops-weekly-idle-check`, `cron(0 9 ? * MON *)`) → Lambda (`idle-resource-checker`) → SNS → Email
- EventBridge (`finops-weekly-digest`, `cron(0 10 ? * MON *)`) → Lambda (`finops-weekly-digest`) → SNS → Email

## Issues Encountered & Fixes
- The `FinOpsAccess` inline IAM policy (Cost Explorer + EC2 + SNS permissions) wasn't attached after the initial `put-role-policy` call. All three Lambdas failed with `AccessDeniedException`/`UnauthorizedOperation` on first invocation. 
Diagnosed via `aws iam list-role-policies` (returned empty), re-ran `put-role-policy`, confirmed with `get-role-policy`, and all three functions succeeded on retry.
- Noted a pre-existing EventBridge rule, `finops-daily-cost-schedule` (`rate(6 hours)`), targeting a different Lambda (`finops-daily-cost-publisher`) from an earlier lab. 
Unrelated to this lab's resources — left untouched for future use.

## How to Update
1. Edit the relevant `lambda/<function>/lambda_function.py`.
2. Re-zip: `cd lambda/<function> && zip function.zip lambda_function.py`
3. Deploy update: `aws lambda update-function-code --function-name <function-name> --zip-file fileb://function.zip`
4. Re-invoke and verify: `aws lambda invoke --function-name <function-name> --payload '{}' /tmp/out.json && cat /tmp/out.json`

## Screenshots
- `screenshots/daily-cost-email.png`
- `screenshots/idle-resource-email.png`
- `screenshots/weekly-digest-email.png`
