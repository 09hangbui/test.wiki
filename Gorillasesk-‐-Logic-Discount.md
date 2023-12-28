
After check freshbooks. We need confirm requirement before start:

- We will add button link "Add a discount" under "Sub total".
- When we click on "Add a discount" it will show pop-up with title "Add a Discount" (UI format default of GD). We will show label and text box allow enter ? % of invoice total. Same freshbooks.
- After save discount. We will instead "Add a Discount" by link label "?% Discount."
- Also allow edit or delete Discount at here.
- Tax = (Subtotal -  Discount)* %Tax
- We don't need manager discount same freshbooks. We will allow they add and save discount direct on invoice.
- We will apply and show discount on PDF and print Invoice.
We just apply calculate about taxes save Freshbook. We hasn’t applied change UI
Updated Requirement:
- Sub-total invoice include total of items >= 0
- Discount invoice invoice total of items <0
- Will show % discount base on values of items is <0
- Taxes will calculated after we know total of item will discount by ?%
- Logic base on Freshbook.
- Need apply and check all pdf, print invoice, reports...
Example:
Item A price 20. qty 1. Tax1: 1%, tax2: 2%
Item B price 30, Qty 1, Tax3: 6%
=> Sub total: 50
=> Discount Item C 4%=-2
=> Tax 1=( 20 - (20*4%)) *1%= 0.192
=> Tax 2= (20-(20*4%))*2%=0.38
=> Tax 3= (30- (30*4%))*6%= 1.73
=> Total= Subtotal - discount- tax 1- taxt 2- taxt 3= 50 - 2 + 0.19+0.38 + 1.73 = 50.3
