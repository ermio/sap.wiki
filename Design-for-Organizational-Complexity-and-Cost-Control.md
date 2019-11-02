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


one account for the company different accounts peer employee ( small company that has multiple developers)
one account for the company and then IAM users for employees 
one account for the company and an account company department or team.
( to see aggregate to separate the resources per departmen and And also if you would like the cost of services to be very clear and accountability payroll department.

So that is common as well.

And the question that we have now is if I use either one of these different structures how can I have

the cost oversight how can I have the control how can I handle the accounting and billing for for whatever

structure that I have on NWS and still have control over the costs and budgets Pier account.

So one way to do that that you can have each account receivable.

So now I have multiple departments I would have one for the corporate and then one for each department

and each department receives a bill and it is treated as a cost center.

That is one way to do it and each account in this case is a peer account each account covers a bill.

Or another way to do it and especially for this one for this type of structures is you can use what

we call the consolidated billing and now it appears is coming with a new way of establishing organizations

only the obvious which is that it abuse organizations.

However for that old exam it every organization is not heavily tested or is not touched.

But for the new exam he is a pro that is coming as of February 3rd.

It's going to be heavily tested like in the beta exam it was right and left w US database organizations

and organization unit.

So on and so forth.

Okay so consider billing feature of this organization can be used to consolidate multiple member accounts

under one master or record the payer account.

So what it can do with consolidated billing if you have different account instead of having a bill per

account and having each account receive a bill and put a contact person and all that stuff then you

can have one master account and these accounts will be called the linked account and we'll touch on

that in more details.

And now the master account receives the billing for all of them and it has a lot of other benefits that

also we will cover shortly.

So what is consolidated billing from what we briefly understood it is designed to simplify the accounting

and lets clients take advantage of lower priced usage tiers for many services.

And again we're going to explain what that means.

So let's talk about the pricing tiers.

Let's talk about 3 4 for instance in S. three when you talking about you are saving from one to 40 terabytes.

That is a price to your per gigabyte.

If you go let's say from 41 to 80 then there is a cheaper price per gigabyte if you go beyond that.

There is a cheaper.

So basically the pricing is tiers based on your usage.

The more you use the cheaper it becomes peer gigabyte something the less services are priced in tiers

which you specify unit costs for defined amounts of GW as usage as the usage increases.

It crosses a threshold into new pricing tiers that specify lower unit cost for additional usage in a

month to measure usage.

It obvious treats all accounts in an organization as a single account.

If you are using consolidating billing and you have one master account and linked account then the whole

usage for the different accounts per service is considered as a one account service.

So it just perceives all the usage of three and all the different accounts as if it was one single account

using all that use it.

And based on that it will apply the pricing tier that applies to the aggregate usage which is very likely

to yield lower per unit pricing tier based on the member accounts don't reach tier thresholds individually.

So in the case of consolidated billing it just will not account for this account by itself.

Let's say this one is going to use 10 terabytes 10 terabytes 10 terabytes 15 terabytes 15 terabytes

so each account is within the one to 40 terabyte.

So you would expect that each one will be treated separately as the one to 40 terabyte tier.

But it's not like that.

This is 10 plus 10 plus 10 plus 15 that is 60 terabytes.

So you are in the 40 to 80 terabytes.

So that account as a whole is treated.

And then there are cost savings.

What if the master account was actually a service provider.

Yes.

So you have companies they don't want to hire obviously resources or anything they would outsource the

whole thing about it.

Yes to a third party.

And the third party will have them will have the 82 two instances would have the log balances for them.

Will have the storage everything for them and the billing as well.

So now the service provider is making more margin based on the savings from different accounts.

So instead all usage in the organization not each account individually is aggregated for each service

which insures faster and lower price tiers as each month begins the service usage is reset to zero.

We know that it goes by monthly bills each year service publishes its pricing information independently

can use constant billing feature in this organization to do what to consolidate billing and payment

for multiple accounts.

The Master and the linked account.

Every organization in this organization has a master account which is the payer account that pays the

charges for all the member accounts.

The master account is called the payer account and the member account is called a linked account.

So one way of controlling costs having cost oversight and splitting or having cost centers where you

can bill each department based on their usage is using consolidated billing revenue as support is per

individual account.

So if this is a your basic or higher support within IBS is still going to pay that account.

The limits are paid the individual account as well not the master account benefits of using consolidated

billing.

One is one bill the client gets one bill for multiple accounts.

Easy tracking the client can track the charges across multiple accounts and download the combined cost

and usage data so you can have the combined cost.

But still you can also have visibility into what each account has used.

Combined usage and that as we mentioned the pricing tiers and volume discount and there is no extra

fee that is a beautiful thing that you are not charged extra for using consolidated billing.

