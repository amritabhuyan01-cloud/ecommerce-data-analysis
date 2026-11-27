SELECT * FROM ecommerce_sales.ecommerce_sales_analytics_5000;
=============
Data Cleaning
=============

SELECT COUNT(*) FROM ecommerce_sales.ecommerce_sales_analytics_5000;

SET sql_safe_updates=0;
Update ecommerce_sales.ecommerce_sales_analytics_5000
set Order_date=
CASE
When order_date like '%/%'
then str_to_date(order_date,'%m/%e/%Y')
when order_date like '%-%'
then str_to_date(order_date,'%m-%d-%Y')
End;
SET sql_safe_updates=1;

SELECT * FROM ecommerce_sales.ecommerce_sales_analytics_5000
where order_id is null
or order_date is null
or customer_id is null
or product_category is null
or region is null
or quantity is null
or unit_price is null
or discount is null
or payment_method is null
or delivery_days is null
or customer_rating is null
or revenue is null;

With duplicate_data AS 
(select*,
row_number()over(partition by order_date,customer_id,product_category,region,quantity,
unit_price,discount,payment_method,delivery_days,customer_rating,revenue)AS row_num
from ecommerce_sales.ecommerce_sales_analytics_5000
)
 select * 
 from duplicate_data
 where row_num>1;
 
 
 create table ecommerce_sales_analytics2
 (order_id int ,
order_date text ,
customer_id int ,
product_category text ,
region text ,
quantity int ,
unit_price double ,
discount double ,
payment_method text ,
delivery_days int ,
customer_rating double ,
revenue int ,
row_num int
 );
 
 
 insert into ecommerce_sales_analytics2
 select*,
row_number()over(partition by order_date,customer_id,product_category,region,quantity,
unit_price,discount,payment_method,delivery_days,customer_rating,revenue)AS row_num
from ecommerce_sales.ecommerce_sales_analytics_5000;


================
Data Exploration
================


select product_category,sum(revenue) as total_revenue
from  ecommerce_sales_analytics2
group by product_category
order by  total_revenue desc;

select region,sum(revenue) as total_revenue
from  ecommerce_sales_analytics2
group by region
order by  total_revenue desc;

select payment_method,sum(revenue) as total_revenue
from  ecommerce_sales_analytics2
group by payment_method
order by  total_revenue desc;

select product_category,sum(quantity) as total_quantity
from  ecommerce_sales_analytics2
group by product_category
order by  total_quantity desc;
select product_category,sum(revenue) as total_revenue
from  ecommerce_sales_analytics2
group by product_category
order by  total_revenue desc;

select order_date,sum(revenue) as total_revenue
from  ecommerce_sales_analytics2
group by order_date
order by  total_revenue desc
limit 10;

select month(order_date)as month,
sum(revenue)
from ecommerce_sales_analytics2
group by month(order_date)
order by month;

select product_category,avg(customer_rating) as rating
from ecommerce_sales_analytics2
group by product_category
order by rating desc;

select region,avg(delivery_days) as delivery
from ecommerce_sales_analytics2
group by region
order by delivery desc;


select discount,
sum(revenue)
from ecommerce_sales_analytics2
group by discount
order by discount desc;

SELECT
discount,
COUNT(*) AS total_orders,
SUM(revenue) AS total_revenue,
AVG(revenue) AS avg_revenue
FROM ecommerce_sales_analytics2
GROUP BY discount
ORDER BY discount;

SELECT
customer_id,
SUM(revenue) AS total_spent
FROM ecommerce_sales_analytics2
GROUP BY customer_id
ORDER BY total_spent DESC
LIMIT 10;

=======
KPIS
=======


##Total Revenue
Select sum(revenue) AS total_revenue
from ecommerce_sales_analytics2;

##Total Customer
Select count(DISTINCT customer_id) AS total_customer
from ecommerce_sales_analytics2;

##Total Order
Select count(Distinct order_id) AS Total_orders
from ecommerce_sales_analytics2;

#Avg. Order Value
Select sum(revenue)/count(Distinct order_id) as average_order_value
from ecommerce_sales_analytics2;
