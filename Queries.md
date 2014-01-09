Below are some basic queries that are helpful for reports in the app.

SELECT sum(price)
FROM books_book
WHERE `status` IN ('S', 'P')
        AND sell_date >= '2013-08-20'

SELECT sum(price)
FROM books_book
WHERE `status` = 'P'
        AND sell_date >= '2013-08-20'