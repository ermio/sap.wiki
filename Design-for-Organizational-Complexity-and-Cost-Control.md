# Design for Organizational Complexity and Cost Control.

1. cost management and consolidate billing.

2. AWS cost explorer and AWS budgets.

3. consolidating billing and Billing strategies

4. billing alerts SNS. notifications and billing scenarios.

5. cost allocation tags and Resource groups

6. cost optimization.

7. AWS organizations 

## Introduction to Cost Management and Consolidated Billing
It is a service that is used to pay the bills bills monitor the account usage and budget aws costs.

costs exceed a threshold 
billing alarms and the biggest investments in AWS resources you can break down you can view and filter

based on services and you can find out which one is getting the bigger investment or chunk of the bill

in your account when working with multiple database accounts.

It simplifies the associated accounting and that is the consolidated billing part that we'll be covering


1. one account for the company different accounts peer employee ( small company that has multiple developers)
2. one account for the company and then IAM users for employees 
3. one account for the company and an account company department or team.
( to see aggregate to separate the resources per departmen and And also if you would like the cost of services to be very clear and accountability payroll department.


## how can I handle the accounting and billing for for whatever

# Consolidated billing feature of aws organization
consider billing feature of this organization can be used to consolidate multiple member accounts
under one master or record the payer account.

it is designed to simplify the accounting and lets clients take advantage of lower priced usage tiers for many services.

## S3 price tier
1 one to 40 terabytes, 41 to 80 then there is a cheaper price per gigabyte if you go beyond that.

- some AWs services are priced in tiers, which you specify unit costs for defined amounts of usage.

- As usage as the usage increases, It crosses a threshold into new pricing tiers that specify lower unit cost for 
  additional usage in a month.

- It obvious treats all accounts in an organization as a single account.

- If you are using consolidating billing and you have one master account (payer) and linked account (member) 

##AWS support is per individual account.
##AWS limits are per individual account, not the master account. 

benefits of using consolidated billing.

One is one bill the client gets one bill for multiple accounts.

Easy tracking 
the client can track the charges across multiple accounts and download the combined cost and usage data so you can have the combined cost.

Combined usage a
volume discount and reserved instance discount.
