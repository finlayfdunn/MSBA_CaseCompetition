# MSBA_CaseCompetition
Hi Everyone. This is a portfolio that includes all of my individual notebooks from the 2025 MSBA Capstone Competition. 

Tools:
- Python: Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn
- Avenues: Google Colab, Jupyter Notebooks


### Business Problem and Project Objective

Swire Coca Cola's new digital ordering platform, MyCoke360, experiences a high rate of cart abandonment. Customers add items to their cart but fail to purchase them before their order window closes. Abandoned carts represent lost revenue, wasted demand, and they weaken the reliability of sales forecasting. The project objective was to use Google Analytics and Orders data to identify behavioral patterns that influence cart abandonment and recovery on MyCoke360. 

### Our Group's Solution
The objective of our team's project was to predict whether a customer will abandon their cart within the first 30% of their Google Analytics Event Window. These windows exist in customers' order windows but they start on the first GA event made by the customer. Based on these predictions, the goal was targeted intervention to prevent cart abandonment and gain more revenue. We built the unique customer-level order windows using each customer's frequency information from the visit plan and cutoff tables. 

### My Contribution
I contributed throughout all phases of our project. My biggest impact was made during the EDA and preparation for modeling stages as I created our master table with all of the unique order windows for each customer. It also included Google Analytics, Orders, Visit Plan, and Cutoff data. This master table had a couple iterations as it had to be tweaked multiple times. It also included the logic for if the cart was abandoned. Each row(order window) in the master table was labeled abandoned if the customer had an add to cart event but no order in the same order window. I also contributed in the creation of some basic models as well as involvement in numerous modeling discussions and code reviews with the team. Finally, I was in charge of our financial impact slide and the revenue-related information that it needed. This required a complicated join process with the Sales table and our master table. I calculated the total revenue lost from abandonment, average revenue lost per order window, and a potential revenue recovery table. This can all be seen in the revenue_costs file in this repo. 

### The Business Value of the Solution
The potential revenue recovery table that I created directly shows how our modeling could save Swire CocaCola lots of money. The calculations in the table are based on the proportion of correctly predicted abandoned carts(recall rate) multiplied by the average revenue lost per order window by the intervention success rate. These revenue recovery numbers are not small and some of them are quite conservative with their success rates. The unique part of our model is that because we predict abandonment at the 30% mark of the GA event window, Swire Coca Cola has plenty of time to intervene and recover these carts. 

### Difficulties Encountered
It is no question that this data was difficult to work with. The concept of cart abandonment at the order window level is also quite complicated because the classes are so imbalanced and a lot of the data is not usable. We learned that many variables such as order type, quantity, etc are NULL when the order window is abandoned, therefore none of those variables can be included in the models. The master table was also quite difficult to construct as many complicated aggregations and joins were needed after the explosion by anchor date and frequency. However, our main struggle was the modeling. We changed course multiples times and could just never seem to find a modeling strategy that did exactly what we wanted. 

### What I Learned in this Project
I learned a few strategies on how to work with imbalanced data. I also learned how to turn messy and scattered data into a reliable model with real business applications. Collaboration and how to work as a team is always something that I continue to improve with projects like this. Finally, I learned a variety of complicated coding techniques as I worked through these datasets. 


