# Search Engine Architecture
1. Web Crawling <br>
2. Index Building <br>
Search engine은 index를 모으고, parsing하고 저장해서 빠르고 정확한 information retrieval을 가능하게 한다. The purpose of storing an index is to optimize speed and performance in finding relevant documents for a search query. Index가 없으면, search engine은 every document in the corpus를 스캔해야하고, 이는 상당한 시간과 computing power를 필요로 한다. <br>
3. Searching <br>

# Web Crawling Policy
1. selection policy: which pages to download <br>
2. re-visit policy: when to check for changes to the pages<br>
3. politeness policy: how to avoid overloading Web sites<br>
4. parallelization policy: how to coordinate distributed Web crawlers<br>
<br>
간단한 search engine을 만들기 위해서는 크게 총 3개의 과정이 필요하다.<br>
1. pages를 crawl하는 slow restartable process<br>
2. a sort of fast data analysis clean up process<br>
3. a final output process that pulls stuff out of there.<br>
<br>

# Page rank algorithm
현재 페이지에서 다른 페이지로 링크를 걸면 outlink라고 부르고, 다른 페이지에서 현재 페이지로 링크가 걸리면 이를 inlink라고 부른다.
Page rank algorithm은 간단하게는, 다른 페이지에서 이 페이지로 걸린 inlink가 많으면 많을 수록 인기있는 페이지로 생각하는 알고리즘이다.<br>
