Welcome to the MortgageCalculator wiki!

Below are the test scenarios for verifying the functionality of Google Mortgage Calculator application

**Test Scenario 1: Check whether the Mortgage Calculator is displayed**

Precondition: Given a user with Chrome browser

| Test Case No|Test Step     | Expected Result |
| ----| ------------- |-------------|
| 1|1)Open chrome browser and enter "Google.com"in the top search bar and click on enter  | User should be able to see google home page with a search bar  |
| | 2)Enter "Google Mortgage Calculator" in the search bar and click on google search button | User should be able to see Mortgage Calculator application on the screen|

**Test Scenario 2: Check whether the Monthly cost and Maximum loan tabs are displayed**

Precondition: Given a user with Chrome browser

| Test Case No|Test Step     | Expected Result |
| ----| ------------- |-------------|
| 1|1)Enter "Google Mortgage Calculator" in the google search bar and click on google search button  | User should be able to see Mortgage Calculator application on the screen and Monthly Cost tab is selected by default and options only related to Monthly Cost tab like Mortgage amount,Interest rate, Mortgage period,Total cost of mortgage, monthly payments should be displayed |
| 2|1)Open Google Mortgage calculator application and Click on Maximum loan tab  | User should be able to see that Maximum loan Cost tab is selected and options only related to Maximum tab like Monthly payments,Interest rate, Mortgage period, Total cost of mortgage, borrow amount should be displayed  |

**Test Scenario 3: Check the functionality of Monthly cost**

Precondition: Given a user with Chrome browser on Google Mortgage calculator application Monthly cost tab

Formula for Total Mortgage Cost:
1) When Annual Interest Rate!= 0

Total Mortgage Cost = amount x monthlyRate x periodInMonths / (1 - Math.pow(1 + monthlyRate, -periodInMonths))
where periodInMonths=periodInYears x 12
monthlyRate=AnnualIntrestRate/1200

2) When Annual Interest Rate =0
 
Total Mortgage Cost= amount 

Formula for Monthly Payments:
1) When Annual Interest Rate!= 0

Monthly payment = amount x monthlyRate x Math.pow(1 + monthlyRate, periodInMonths) / (Math.pow(1 + monthlyRate, periodInMonths) - 1);
where periodInMonths=periodInYears x 12
monthlyRate=AnnualIntrestRate/1200

2) When Annual Interest Rate =0
 
Monthly payment= amount  / periodInMonths where periodInMonths=periodInYears x 12

| Test Case No|Test Case Description |Test Step     | Expected Result |
| ----| ------------- |-------------| ------------- |
| 1|Mortgage amount > Interest rate|1)Enter any four digit value for mortgage amount | User should be able to see that entered value is displayed under Mortgage amount |
| ||2)Enter any two digit value for interest rate | User should be able to see that entered value is displayed under Interest rate |
| ||3)Select any value for the mortgage period  | User should be able to see that selected value is displayed under Mortgage Period |
| | | | Values for total cost mortgage and monthly payments should be calculated according to their respective Formula 1 and  displayed accordingly  |
| 2|Interest rate=0|1)Enter any four digit value for mortgage amount | User should be able to see that entered value is displayed under Mortgage amount |
| ||2)Enter '0' for interest rate | User should be able to see that '0' is displayed under Interest rate |
| ||3)Select any value for the mortgage period  | User should be able to see that selected value is displayed under Mortgage Period |
| ||  | Values for total cost mortgage and monthly payments should be calculated according to their respective Formula 2 and  displayed accordingly |
| 3|Mortgage amount= 0|1)Enter '0' for mortgage amount | User should be able to see that '0' is displayed under Mortgage amount |
| ||2)Enter any two digit for interest rate | User should be able to see entered value is displayed under Interest rate |
| ||3)Select any value for the mortgage period  | User should be able to see that selected value is displayed under Mortgage Period |
| ||  | Values for total cost mortgage and monthly payments should be calculated according to their respective Formula 1 and  displayed accordingly |
| 4|Mortgage amount= 0 & Interest rate= 0|1)Enter '0' for mortgage amount | User should be able to see that '0' is displayed under Mortgage amount |
| ||2)Enter '0' for interest rate | User should be able to see that '0' is displayed under Interest rate |
| ||3)Select any value for the mortgage period  | User should be able to see that selected value is displayed under Mortgage Period |
| | | | Values for total cost mortgage and monthly payments should be calculated according to their respective Formula 2 and  displayed accordingly |
| 5|Mortgage amount= -ve & Interest rate= -ve|1)Enter 4 digit negative value for mortgage amount | User should be able to see that positive value of the entered number is  displayed under Mortgage amount |
| ||2)Enter 2 digit negative value for interest rate | User should be able to see that positive value of the entered number is  displayed under Interest rate |
| ||3)Select any value for the mortgage period  | User should be able to see that selected value is displayed under Mortgage Period |
| ||  | Values for total cost mortgage and monthly payments should be calculated according to their respective Formula 1 and  displayed accordingly  |
| 6|Mortgage amount= -ve & Interest rate= +ve|1)Enter 4 digit negative value for mortgage amount | User should be able to see that positive value of the entered number is  displayed under Mortgage amount |
| ||2)Enter 2 digit positive value for interest rate | User should be able to see that the entered number is  displayed under Interest rate |
| ||3)Select any value for the mortgage period  | User should be able to see that selected value is displayed under Mortgage Period |
| | | | Values for total cost mortgage and monthly payments should be calculated according to their respective Formula 1 and  displayed accordingly |
| 7|Mortgage amount= +ve & Interest rate= -ve|1)Enter  any 4 digit positive value for mortgage amount | User should be able to see that the entered number is  displayed under Mortgage amount |
| ||2)Enter any 2 digit negative value for interest rate | User should be able to see that the positive value of the entered number is  displayed under Interest rate |
| ||3)Select any value for the mortgage period  | User should be able to see that selected value is displayed under Mortgage Period |
| | | | Values for total cost mortgage and monthly payments should be calculated according to their respective Formula 1 and  displayed accordingly |
| 8|Mortgage amount= -ve & Interest rate= 0|1)Enter  any 4 digit negative value for mortgage amount | User should be able to see that the positive value of the entered number is  displayed under Mortgage amount |
| ||2)Enter '0' for interest rate | User should be able to see that '0' is  displayed under Interest rate |
| ||3)Select any value for the mortgage period  | User should be able to see that selected value is displayed under Mortgage Period |
| ||  | Values for total cost mortgage and monthly payments should be calculated according to their respective Formula 2 and  displayed accordingly |
| 9|Mortgage amount= 0 & Interest rate= -ve|1)Enter  '0' for mortgage amount | User should be able to see that '0' is  displayed under Mortgage amount |
| ||2)Enter any 2 digit negative value  for interest rate | User should be able to see that the positive value of the entered number is  displayed under Interest rate |
| ||3)Select any value for the mortgage period  | User should be able to see that selected value is displayed under Mortgage Period |
| | | | Values for total cost mortgage and monthly payments should be calculated according to their respective Formula 1 and  displayed accordingly |
| 10|Mortgage amount < Interest rate|1)Enter  one digit number for mortgage amount | User should be able to see that entered number is  displayed under Mortgage amount |
| ||2)Enter any four digit value  for interest rate | User should be able to see that the entered number is  displayed under Interest rate |
| ||3)Select any value for the mortgage period  | User should be able to see that selected value is displayed under Mortgage Period |
| | | | Values for total cost mortgage and monthly payments should be calculated according to their respective Formula 1 and  displayed accordingly  |

->Test cases with more digit values for mortgage amount and interest rate can also be added 


**Test Scenario 4: Check the functionality of Maximum loan**

Precondition: Given a user  with Chrome browser is on Google Mortgage application Maximum Loan tab

Formula for Total Mortgage Cost:

1) Total Mortgage Cost = amount x periodInMonths
where periodInMonths = periodInYears x 12

Formula for Borrow Amount:
1) When Annual Interest Rate!= 0

Borrow Amount = monthlyPaymentAmount x ((Math.pow(1 + monthlyRate, periodInMonths)) - 1) / (monthlyRate x Math.pow(1 + monthlyRate, periodInMonths));
where periodInMonths=periodInYears x 12
monthlyRate=AnnualIntrestRate/1200

2) When Annual Interest Rate =0
 
Borrow Amount == monthlyPaymentAmount  x  periodInMonths where periodInMonths=periodInYears x 12

| Test Case No|Test Case Description |Test Step     | Expected Result |
|----| ------------- |-------------| ------------- |
| 1|Monthly payment > Interest rate|1)Enter any four digit value for monthly payment | User should be able to see that entered value is displayed under Monthly payments |
| ||2)Enter any two digit value for interest rate | User should be able to see that entered value is displayed under Interest rate |
| ||3)Select any value for the mortgage period  | User should be able to see that selected value is displayed under Mortgage Period |
| | | | Values for total cost mortgage , borrow amount should be calculated according to their respective Formula 1 and displayed accordingly  |
| 2|Interest rate=0|1)Enter any four digit value for monthly payment | User should be able to see that entered value is displayed under Monthly payments |
| ||2)Enter '0' for interest rate | User should be able to see that '0' is displayed under Interest rate |
| ||3)Select any value for the mortgage period  | User should be able to see that selected value is displayed under Mortgage Period |
| | | | Values for total cost mortgage should be  calculated according to respective Formula 1 and borrow amount should be calculated according to respective Formula 2 and displayed accordingly  |
| 3|Monthly payment amount= 0|1)Enter '0' for monthly payment | User should be able to see that '0' is displayed under Monthly payments |
| ||2)Enter any two digit for interest rate | User should be able to see entered value is displayed under Interest rate |
| ||3)Select any value for the mortgage period  | User should be able to see that selected value is displayed under Mortgage Period |
| | | |Values for total cost mortgage , borrow amount should be calculated according to their respective Formula 1 and displayed accordingly  |
| 4|Monthly payment = 0 & Interest rate= 0|1)Enter '0' for monthly payment | User should be able to see that '0' is displayed under Monthly payments |
| ||2)Enter '0' for interest rate | User should be able to see that '0' is displayed under Interest rate |
| ||3)Select any value for the mortgage period  | User should be able to see that selected value is displayed under Mortgage Period |
| | | | Values for total cost mortgage should be  calculated according to respective Formula 1 and borrow amount should be calculated according to respective Formula 2 and displayed accordingly |
| 5|Monthly payment= -ve & Interest rate= -ve|1)Enter 4 digit negative value for monthly payment | User should be able to see that positive value of the entered number is  displayed under Monthly payments |
| ||2)Enter 2 digit negative value for interest rate | User should be able to see that positive value of the entered number is  displayed under Interest rate |
| ||3)Select any value for the mortgage period  | User should be able to see that selected value is displayed under Mortgage Period |
| | | |Values for total cost mortgage , borrow amount should be calculated according to their respective Formula 1 and displayed accordingly  |
| 6|Monthly payment= -ve & Interest rate= +ve|1)Enter 4 digit negative value for monthly payment | User should be able to see that positive value of the entered number is  displayed under Monthly payments |
| ||2)Enter 2 digit positive value for interest rate | User should be able to see that the entered number is  displayed under Interest rate |
| ||3)Select any value for the mortgage period  | User should be able to see that selected value is displayed under Mortgage Period |
| | | |Values for total cost mortgage , borrow amount should be calculated according to their respective Formula 1 and displayed accordingly |
| 7|Monthly payment= +ve & Interest rate= -ve|1)Enter  any 4 digit positive value for monthly payment | User should be able to see that the entered number is  displayed under Monthly payments |
| ||2)Enter any 2 digit negative value for interest rate | User should be able to see that the positive value of the entered number is  displayed under Interest rate |
| ||3)Select any value for the mortgage period  | User should be able to see that selected value is displayed under Mortgage Period |
| | | | Values for total cost mortgage , borrow amount should be calculated according to their respective Formula 1 and displayed accordingly  |
| 8|Monthly payment= -ve & Interest rate= 0|1)Enter  any 4 digit negative value for monthly payment | User should be able to see that the positive value of the entered number is  displayed under Monthly payments |
| ||2)Enter '0' for interest rate | User should be able to see that '0' is  displayed under Interest rate |
| ||3)Select any value for the mortgage period  | User should be able to see that selected value is displayed under Mortgage Period |
| | | | Values for total cost mortgage should be  calculated according to respective Formula 1 and borrow amount should be calculated according to respective Formula 2 and displayed accordingly |
| 9|Monthly payment= 0 & Interest rate= -ve|1)Enter  '0' for monthly payment | User should be able to see that '0' is  displayed under Monthly payments |
| ||2)Enter any 2 digit negative value  for interest rate | User should be able to see that the positive value of the entered number is  displayed under Interest rate |
| ||3)Select any value for the mortgage period  | User should be able to see that selected value is displayed under Mortgage Period |
| | | | Values for total cost mortgage , borrow amount should be calculated according to their respective Formula 1 and displayed accordingly  |
| 10|Monthly payment < Interest rate|1)Enter  one digit number for monthly payment | User should be able to see that entered number is  displayed under Monthly payments |
| ||2)Enter any four digit value  for interest rate | User should be able to see that the entered number is  displayed under Interest rate |
| ||3)Select any value for the mortgage period  | User should be able to see that selected value is displayed under Mortgage Period |
| | | | Values for total cost mortgage , borrow amount should be calculated according to their respective Formula 1 and displayed accordingly |

->Test cases with more digit values for monthly payments and interest rate can also be added 