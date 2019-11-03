# cost explorer.

- costs data as a graph.
- Filter grahs by values such as API operation, AZ, AWS service, custom cost allocation tag,
EC2 instance type, purchase option, region,  usage type,  usage type group and more

- when using consolidtated billing,  you can also filter by member account
- in addition, you can see a forcast of future costs based on your historical cost data

## AWS budget is not a free service.

You only get two for free two budgets you can create for free but then you'll have to pay and you can
have up to 20000 budgets configured.

Aws budgets enable AWS clients to plan their service usage, service costs, and instance reservations
BUdgets provide AWS clients with a way to see the following information: 
	- How close the plan is to the budgeted amount or to the free tier limits
	- The account(s) usage to date, including how have been used of the Reserved instances (RIs)
- THe current estimated charges from AWS and how much the predicted usage will incur in charges by the end of the month
- How much of the set budget has been used

- Budgets use the cost visualization provided by AWS cost Explorer to show the status of an account't budgets. 
- Budgets can be used to create SNS 
	- when the usage goes over the budgeted amounts 
	- when the estimaged (forcasted) costs exceed the configured budgets.
- AWS Budges information is updated up to three times a day
- Budgets track the relevant unblended costs, subscriptions, refunds and RIs.




The following types of budgets can be created:
 - cost budgest -  Plan how much is desired to spend on a service
 -  usage budgest -  plan how much i sdesired to use on one or more servies.
 -  RI Utilization budges - Define a utilization threshold and receive alerts when the RI usage falls below that threshold.
	. This shows whether the RIs are unused or under-utilized  
 - RI coverage budgest - Define a coverage threshold and receive alerts when the number of instance hours that are covered
by RIs fall below that threshold


## AWS Budgets and AWS Organizations
- single accounts and master and member accounts in an AWS organizations organization can, be default, creat budgets
-  when you create a budget,  AWS budgets provides a cost explrer graph to help visualize the incurrred cost and usage.
- If not enabled, AWS budgets enables cost explorer when the first budget is created
-  THe budget can be created without enabling cost explorer. 
   -  it can take up to 24 hours for this graph to appear after you or AWS Budgets enables Cost Explorer

If you use consolidated billing in an organization and you own the master account, 
you can use IAM policies to control access to budgets by member accounts.

By default, owners of member accounts can create their own budgets but can't create 
or edit bugets for other users.
Use IAM to allow another account to administer your budget.

##  What's the blended cost.

The average price or the average price is PER services usage is called a blended cost and blended is

the actual usage.

What kind of budget can I can I create.

You can create cost budgets so this is will help you to plan how much is desire to spend on a single

service.

I can do usage budgets.

This one can go as granular as one service or you can say it pay multiple services not just one deserved

instance utilization budgets and reserved instance coverage budgets the utilization budgets define utilization

threshold and receive alerts when there are usage falls below that threshold.

I have both the eyes and I would like to ensure that if I am using them less than 50 percent utilization

then I want to be alerted.

Why.

Because I'm not going to renew the other 50 percent if I'm going from falling consistently below that

and our eyes coverage budgets define the coverage threshold and receive alerts when the number of instance

hours that are covered by our eyes footfall below the threshold that you have had in various budgets

and established organizations.

Now how can I use it as budgets if I'm using consolidated billing.

What are the benefits that I can use.

Single accounts and a master account in the Consolidated billing can by default create budgets linked

accounts or the master account.



