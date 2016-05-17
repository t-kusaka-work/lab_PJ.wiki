Welcome to the lab_PJ wiki!

SQLチックに結合する方法
books = Book.joins('LEFT JOIN reviews ON reviews.book_id = books.id').select('books.*, reviews.body').where('books.id = ? AND reviews.user_id = ?', 1, 999)
