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
So one good thing about the budget as well is it tracks your usage and based on the information of what

you have used it can alert you that you are going to cross your budget for this month.

Based on that usage so you can be alerted with that how much of the city budget has been used.

So how much is used.

I had said three thousand dollars so far you have used fourteen hundred dollars and you are halfway

through the month.

So you are good.

It.

Budgets use the cost visualization provide a dubious explorer to show the status of an account budget.

So in order to show it in a graph it will use cost explorer.

For that budgets can be used to create S.A. notifications that will send you notification when when

the usage goes over a budgeted amount.

So I have a budgeted amount and based on the forecast it will see that you are going to cross that or

you have already crossed that depending on the official that you set or when the estimated or forecasted

based on your current usage through the month.

It looks like you are going to cross your budgeted amount so you can get an education as soon as Italy

s realizes that this is most probably going to happen.

But this information is updated up to three times a day and it will track the relevant and blended cost

subscriptions refunds and our eyes.

There is a term used in Europe yes about the blended cost.

What's the blended cost.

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

They can create budget when you create a budget in.

Budgets provide a caustic paragraph to help visualize the incurred cost and usage and if you have not

enabled cost explorer then it obvious budgets will enable cost of closure when the first budget is created.

Why.

Because it needs to provide you that visual data that you can look at graphs.

The budget can be created without enabling cost explorer as well and it will take sometimes until you

see your data in cost explorer up to 24 hours.

