**DISTRIBUTION OF THE USERS` NUMBER BY CHANNELS**
```
SELECT COUNT(DISTINCT user_id) AS amount_users, acquisition_channel
FROM users
GROUP BY acquisition_channel
```
<img width="572" height="171" alt="image" src="https://github.com/user-attachments/assets/1b201467-cf2a-45d9-939b-fbef8cf186f2" />
     product  amount_products  share
0     annual               17    5.0
1    monthly              246   81.0
2  quarterly               40   13.0

**SHARE OF COMPLEATED LESSONS OUT OF VIEVED LESSONS**
```
WITH users_viewed AS
        (SELECT COUNT(U.user_id) AS amount_users_viewed, platform
        FROM users AS U
        INNER JOIN events AS E ON U.user_id = E.user_id
        WHERE event_name = 'lesson_viewed'
        GROUP BY platform),

        users_completed AS
        (SELECT COUNT(U.user_id) AS amount_users_completed, platform
        FROM users AS U
        INNER JOIN events AS E ON U.user_id = E.user_id
        WHERE event_name = 'lesson_completed'
        GROUP BY platform)  

SELECT V.platform, V.amount_users_viewed, C.amount_users_completed, ROUND(100*C.amount_users_completed/V.amount_users_viewed, 1) AS share
FROM users_viewed AS V
INNER JOIN users_completed AS C ON V.platform = C.platform
GROUP BY V.platform
```
<img width="1048" height="162" alt="image" src="https://github.com/user-attachments/assets/94cd2362-dcb3-4fd5-b2d8-cbce6caa7c17" />

**SHARE OF PURCHASED PERIOD**
```
WITH amount_by_chennels AS
        (SELECT product, COUNT(product) AS amount_products
        FROM payments
        GROUP BY product)
SELECT product, amount_products, ROUND(100 * amount_products / SUM(amount_products) OVER (), 1) AS share
FROM amount_by_chennels
```
<img width="589" height="157" alt="image" src="https://github.com/user-attachments/assets/cdac0316-9a4c-4e53-886c-ae905390709e" />
