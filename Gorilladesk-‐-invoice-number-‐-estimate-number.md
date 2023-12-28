Invoice number auto generated = invoice number of invoice before + 1

Ex: If you create invoice and try to enter invoice number = 10031270 and save invoice.
Then you create invoice and don't enter invoice number to system auto get invoice number :
=> System auto generated = 10031270+1= 10031271

Right now, max invoice number of list serial invoice numbers on your company is 11983. You should manual update or add new invoice and enter number invoice is 11984. 
=> System will auto generate next invoice number is 11985.... Until it encounter 10031270, 10031271... (that you created and it already exists) it will ignore and auto generate next number invoice (10031272...)
the cases of user are happening because they used to update the invoice number manually to a 8-digit number, and then the system automatically generate invoice number base on 8-digit number before

Logic of estimate number is same:
Beside:
-	When add new estimate we will prefill on estimate number, not same invoice because invoice just auto generate after save invoice
Ex: about estimate number:
If setting on table owner-settings is 2013. And user used 2017
And when add new estimate, it will pre-fill is 2013. And if will check
1.	If hasn’t exist => Estimate Number =2013 
2.	If existed => Estimate number = 2018
If user save estimate with estimate number is 2018 => Update setting on table owner-settings is 2018
