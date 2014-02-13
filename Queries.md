Below are some basic queries that are helpful for reports in the app.

This one will get the price of books marked as 'Sold' or 'Seller Paid' which have a sell date after the given date.
<pre>
SELECT sum(price)
FROM books_book
WHERE `status` IN ('S', 'P')
        AND sell_date >= '2014-01-01'
</pre>

This one will get the price of books marked as 'Seller Paid' which have a sell date after the given date.
<pre>
SELECT sum(price)
FROM books_book
WHERE `status` = 'P'
        AND sell_date >= '2014-01-01'
</pre>

This one is more complex and will give you the title of a book, show how many times it appears, the book price, how much the seller was actually paid (90% of book price), the date the book was marked as sold, and the date when it was marked Seller Paid. It finds its books based on the log of when they were marked as Seller Paid, not when they were sold.
<pre>
SELECT books_book.id 'ID', books_metabook.title 'Title', COUNT(books_book.id) 'Number Sold', SUM(books_book.price) 'Price', ROUND(.9 * SUM(books_book.price), 2) 'Seller Paid Amount', books_book.sell_date 'Sold On', books_log.`when` 'Logged as Seller Paid', auth_user.username 'Seller Paid by'
FROM books_log
LEFT JOIN books_book ON books_log.book_id = books_book.id
LEFT JOIN books_metabook ON books_book.metabook_id = books_metabook.id
LEFT JOIN auth_user ON books_log.who_id = auth_user.id
WHERE books_log.`action` = 'P' AND books_log.`when` >= '2014-01-01'
GROUP BY books_book.id
ORDER BY books_book.id
</pre>