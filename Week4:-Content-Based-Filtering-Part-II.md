## 1.Content-Based Recommender Assignment
- The whole point of content filtering is to build up a profile of the things that somebody likes or doesn't like. And use that to help recommend or predict their liking of other items.
- Dot product(=inner product;내적) -> e.g., how much does user one like baseball?
  - ```=SUMPRODUCT(baseball_column, user1_column)```
- Multiply(Dot Product) 'row of tastes' against 'each document row'-> Which articles are better or worse, based on that taste profile.
- ```CORREL(document1_row, document2_row)``` -> how similar document1 and document2 are.

