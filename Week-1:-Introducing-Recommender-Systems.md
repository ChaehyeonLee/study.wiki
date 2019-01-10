## [ 01. Introduction ]

### 1.1. Information Retrieval
- Static content base
    - Invest time in indexing content
- Dynamic information need
    - Queries presented in "real time"
- Common approach: TFIDF(Term Frequency Inverse Document Frequency) -> Rank documents by term overlap, Rank terms by frequency

### 1.2. Information Filtering
- 아래와 같은 점에서 Information Retrieval과는 Reverse assumptions
    - Static information need
    - Dynamic content base
- Invest effort in modeling user need
- Pass new content through filters

### 1.3. A Bit of History
- 처음으로 추천 시스템이라고 알려지게 된 것은 The GroupLens Project의 Automated CF.
- Usenet News를 위해 ACF를 사용했는데, 사용자들이 article을 읽고 1~5의 점수를 매긴다. 그리고 이 점수들을 바탕으로 취향이 비슷한 사용자에게 article을 추천해주는 것. It works meaningfully well!
  
- 비슷하게 영화 추천을 예로 들어 CLASSIC COLLABORATIVE FILTERING에 대해 설명하면 그 단계는 다음과 같다.(K-Nearest Neighbor User-User)
- 1. 우선, user들이 여러 영화에 rating -> DB에 저장
- 2. System(C.F.Engine)은 이를 이용해 user 사이의 correlation을 구함
- 3. 그리고 user가 와서 추천을 해달라고 할 때까지 기다림(request)
- 4. 추천을 해달라고 하면, system이 correlations를 이용해 neighborhood를 구함
- 5. 이 neighbors's opinions를 이용해 추천을 해줌(Select itmes; Predict Ratings)


### 1.4. Recommenders
> Tools to help identify worthwhile stuff
- Filtering interfaces; Email filters, clipping services
- Recommendation interfaces; Suggestion lists, "top-n", offers and promotions
- Prediction interfaces; Evaluate candidates, predicted ratings


### 1.5. 중요 Vocabulary
- Rating: expression of preference
    - 1. Explicit rating <- direct from the user
    - 2. Implicit rating <- inferred from user activity
- Prediction: estimate of preference
- Recommendation: selected items for user
- Content: attributes, text, etc either in or about item
- Collaborative: attributes, content of the item itself를 보는 대신, the way that users interact with the item을 보는 것

### 1.6. Recommendation Approaches
- Non-Personalized and Stereotyped
    - popular하거나 아직 popular하지 않더라도 사용(tries this)해보는 사람들이 이것을 좋아하면 추천.
    - 나이, 성별, 사는 곳 등에 따른 stereotype으로 추천
- Product Association
    - 이 물건을 산 사람은 이것도 사더라(또는 좋아하더라)
    - Product Association도 personalized to the individual한 것은 아니지만, at that moment에 아마 당신이 찾고 있거나 어쩌면 당신의 장바구니 들어있는 특정 product의 context와 connected 되어 있다. 
- Content-Based
    - Content-based approaches는 learning what individuals like and building a profile부터 시작한다.(content filtering 또는 information filtering)
    - 그리고 go out and figure out how the items(or the products) that are available match up to that profile.
- Collaborative
    - learn what each person likes from the individual, 그리고 그 사람이 좋아할만한 other things에 대한 추천을 하기 위해 everyone else in a community의 experiences를 사용한다.

### 1.7. Designing Recommender
- 1. Collecting Opinion and Experience Data
- 2. Finding the Relevant Data for a Purpose
- 3. Computing the Recommendations
- 4. Presenting the Data in a Useful Way

### 1.8. Recommenders as Big Data
- Recommenders는 Big Data 기술의 wonderful example이다.  
- Recommender systems are continually adopting new machine learning techniques to squeeze ever more bits of power out of the data that we have to provide better user experience.
  
LensKit toolkit: Open-Source Recommender Toolkit in Java


***


## [ 02.MovieLens Tour ]
- It's an ongoing research platform
- MovieLens allows users to find movies that they want, provide ratings, ...
- User can have a fair amount of control over the recommendation
- Users also tag movies -> using tags we can see similar movies

***

## [ 03. Preferences and Ratings ]
- 광범위하게 말하자면, 우리는 preference를 알고 싶은 것. -> 이후의 lecture에서 psychological things that go into what preference is에 대해 다룰 것임.
- 이 lecture에서는 "what do users do that might tell us something about their preference?"
- 1. Explicit -> Rating, Review, Vote, ...; just ask the users what they think!
- 2. Implicit -> Click, Purchase, Follow, ...; data that is collected from user's actions as they interact with a service

### 3.1 Explicit
- 1. Star Ratings: 별점을 5개, 7개, 10개등으로 늘리거나 half-stars를 가능하게 했을 경우, 사용자가 이러한 expressiveness를 더 좋아한다는 것을 알아냈지만 when we try to use the additional granularity to do recommendation, it doesn't seem to gain us any actual benefit -> So, more information is not necessarily better if users can't use it reliably. but it can still make them happier with the site and feel like they're able to better express their opinions.
- 2. Thumbs and Likes : very common with ephemeral items(that don't have a long life span). And up and down votes provide a very low cost to rate(별점을 얼마나 주지? 와 같은 과정이 필요 없이 내가 이것을 좋아하는가?에 대해서만 생각하면 됨.)

### 3.2. When are ratings provided?
1. Consumption - 그 item을 소비하는 중이나 그 후 즉시; doesn't suffer from memory effects.
2. Memory - some time after experience.
3. Expectation - user가 item을 소비하기 전; This is often the only kind of rating that's really possible for high cost low volume items such as houses or apartments or cars. 다른 item들과 비교했을 때, 많은 집이나 많은 차를 소유해 a lot a Preference data를 제공할 수 있는 사용자는 비교적 적은 수 이다. 따라서, in order to get a large amount of data, all you can go by is what they expect to get based on the description of the item. This also depends on the item description being accurate if you want to accurately gauge user's likely preference.
4. Joke ratings - there are ratings that are sometimes provided that don't have any connection to consumption at all

### 3.3. Implicit
1. Reading Time - correlated reasonably well with their rating of the article
2. Binary actions - Click on link(ad, result, cross-reference), Don't click on link, Purchase, Follow/Friend, ...

### 3.4. Conclusion
1. Recommenders mine what users say and what they do to learn preferences
2. Ratings provide explicit expressions of preference
3. Implicit data benefits from greater volume

***

## [ 04. Predictions and Recommendations ]

- Predictions - Estimates of how much you'll like an item
- Recommendations - Recommendations are suggestions for items you might like(or might fit what you're doing)

### 4.1. Prediction and Recommendation
- Often, the two come together
- Predictions:
    - Pro: helps quantify item
    - Con: provides something falsifiable(gives you something that can be wrong) -> 많은 경우에, 특히 사람들에게 물건을 판매하거나 information을 소비하게 하려고 할 때, 사람들이 "네가 틀렸어" 라고 말할 chance를 주지 않는 것이 낫다. That's why many search engines just give you a list. 
- Recommendations:
    - Pro: provides good choices as a default
    - Con: if perceived as top-n, can result in failure to explore (if top few seem poor)

### 4.2. Another dimension to consider
- 에전에는 "우리가 이것을 오직 너를 위해서 골랐어! 이건 5점 만점에 4.5점이야!"라고 말했다. 이는 explicit prediction. Explicit prediction did call attention to the recommendation or prediction. 
- 그러나 문제점도 있다. Customers often felt they were being pushed towards something. 상점에 들어갔을 때, 나를 잘 알지 못하는 점원이 "당신에게 딱 맞는 TV가 이거야! 나는 당신이 new 60 inch LED를 원하는걸 알고 있어!"라고 말한다고 생각해보자. You have a natural reaction to push back and say "That's not what I wanted. You don't know me that well. All I said was I'm looking for a TV"
- 오히려 그 TV를 좀 더 잘 보이는 선반에 올려둔다고 생각해보자. That might use the very same recommender. but its a softer sell.
- Today, balance between explicit prediction(falsifiable) and coarser granularity(you might like this!).
- balance between these are the best(top-n) and softer presentation(here are some that might be interesting).
- Balance between organic and explicit is one that you have to strike as you design an application.

***

## [ 05. Taxonomy of Recommenders (part1 of 2) ]

### 5.1 Analytical Framework
- Dimensions of Analysis
    - Domain
    - Purpose
    - Recommendation Context
    - Whose Opinions
    - Personalization Level
    - Privacy and Trustworthiness
    - Interfaces
    - Recommendation Algorithms

### 5.2. Domains of Recommendation
- Content to Commerce and Beyond; News, Information, Products, Matchmaking, Sequences(e.g., music playlists, ...)
- One particularly interesting property; New items, Re-recommend old ones

### 5.3. Purpose of Recommendation
- The recommendations themselves(Sales, Information)
- Education of user/customer;
    - example 1> OWL(Organization Wide Learning) Tips -> They were described and they were assigned a particular priority score based on how useful the system thought each command would be to the person learning it.
    - example 2> TripAdvisor -> a recommender site and review site for travel. provides recommendation scores and all sorts of review information. Their goal is to educate us about making the right decision and try to get us to join this community where we'll then give our feedback to the community.
    - example 3> ReferralWeb -> a recommender tied to an expertise finder
- Build a community of users/customers around products or content

### 5.4. Recommendation Context
- "What is the User doing at the time of recommendation?"
-  "How does the context constrain the recommender?"(Groups, 'automatic consumption vs suggestion', level of attention, level of interruption?)-> for example, if the system knows that I'm hanging out with other people, it may make a recommendation for groups rather than for individuals.

### 5.5 Whose Opinion?
- experts? everybody? people like you?
- 'Wine.com'  -> recommendations from experts
- PHOAKS system(a research system) -> what's listed is a set of links that have been frequently endorsed by different people

### 5.6. Personalization Level
- Generic / Non-Personalized; Everyone receives same recommendations
- Demographic; Matches a target group; 예를 들어, Brooks Brothers는 방문자의 다른 웹사이트에서의 activity들을 바탕으로 유추한 generic information을 이용해 front page에 어떤 상품을 보여줄 것인지 결정했다.
- Ephemeral; Matches current activity -> 예를 들어, CDNOW did personalizations commercially for music. very much an ephemeral recommender. CDNOW는 사용자에게 최대 3명의 artists의 이름을 입력하게 하고 이를 이용해 추천을 해줬다. 현재의 CDNOW사이트는 also have persistent long term recommendations
- Persistent; Matches long-term interests

### 5.7. Privacy and Trustworthiness
- "Who knows what about me?"
    - Personal information revealed
    - Indentity
    - Deniability of preferences
- "Is the recommendation honest?"
    - Biases built-in by operator(business rules)
    - Vulnerability to external manipulation
    - Transparency of "recommenders"; Reputation

### 5.8. Interfaces
- Types of Output; Predictions, Recommendations, Filtering, Organic vs. Explicit presentation
- Types of Input; Explicit, Implicit

### 5.9. Recommendation Algorithms
- Non-Personalized Summary Statistics
- Content-Based Filtering
    - Information Filtering
    - Knowledge-Based
- Collaborative Filtering
    - User-User
    - Item-Item
    - Dimensionality Reduction
- Others
    - Critique / Interview Based Recommendations
    - Hybrid Techniques

***

## [ 06. Taxonomy of Recommenders (part2 of 2) ]

### 6.1. From the Abstract to the Specific
- Basic Model
    - Users
    - Items
    - Ratings
    - (Community)

### 6.2. Non-Personalized Summary Stats
- External Community Data; Best-seller; Most popular; Trending Hot
- Summary of Community Ratings; Best-liked
    - for example, the summary stats in the ratings fo a hotel site like TripAdvisor. Item은 Hotel이 될 것이고, User은 Visitor이 될 것이다. When somebody comes in and says, "how good is this hotel?" -> We go through the ratings for this hotel, pull out all the ratings that match this hotel and report the average

### 6.3. Content-Based Filtering
- Users rate items -> from that we build a model of user preferences against the item attributes
- 영화를 예를 들어 생각해보면, 당신이 어떤 장르를 좋아하는지/싫어하는지 , 어떤 영화배우를 좋아하는지/싫어하는지 we learn all that because we can map the things you've rated against the attributes of those products(movies, in this case)
- There are other ways to do content-based filtering(Alternative)
    -  knowledge-based recommender systems that use the item attributes to form a model of an item space and users navigate interactively through that space.
- Content-Based Filtering이 효과적인 예는,
    - 1. Personalized news feeds; Because news is coming out so quickly that you may not want to wait to hear what other people have to say. -> Most news systems are based on learning or explicitly being taught the topics you care about.
    - 2. Artist or Genre music feeds; You could build up a content-based profile about which artists that you like, which genres of music that you like, ...
- 영화를 예로 들어 설명하자면,
    - Movies는 Item이 되고, 이 각각의 Movie는 genre, actor/actress, director,...등의 properties를 가지고 있다. User는 User Model을 가지고 있고, 이 User Model은 User가 무슨 영화를 좋아하는지가 아니라, 어떤 property의 영화를 좋아하는지에 대한 table을 가지고 있다. User가 Ratings를 할 때 마다 이 table은 update되게 된다. 그리고 이후에 다른 영화가 내 User Model에 있는 attributes들과 얼마나 match하는 가에 따라 영화를 추천하게 된다.

### 6.4. Personalized Collaborative Filtering
- Use opinions of others to predict/recommend
- User model -> set of ratings
- Item model -> set of ratings
- all of the attributes and models can drop off of our diagram
- Instead, what we have left is a common core, a sparse matrix of ratings(If the matrix is close to full, we don't need a recommender system. We know everybody's opinions about everything. But, in fact, in this case we don't know everybody's opinions)
    - And our goal is to either fill in those missing values(predict)
    - Or select promising cells that might be ones that we want to recommend(recommend)
- Several different techniques
    - 1. User-user collaborative filtering 
        - You select a neighborhood of people with similar taste and use their opinions.(variant: select people you know/trust)
    - 2. Item-item collaborative filtering -
        - Pre-compute similarity among items via ratings
        - Use own ratings to triangulate for recommendations
        - This turns the matrix problem sideways, and as we'll see later in the course, this has some performance advantages, but also changes the nature of the recommendations.
    - 3. Dimensionality reduction
        -  You create a lower dimensionality matrix through mathematical techniques that compress the matrix and directly find a representation of taste
        - The interesting thing here is that the math works out so that I don't know what those dimensions are, but they're optimal which can be pretty cool. 

### 6.5. Note on Evaluation
- To properly understand relative merits of each approach, we will spend significant time on evaluation
- We'll be looking at many types of evaluation
    - 1. Accuracy of predictions
    - 2. Usefulness of recommendations
        - Correctness
        - Non-obviousness
        - Whether you can deliver a diverse set of recommendations
    - 3. Computational performance
    - 등등

### 6.6. Other Approaches
- Interactive recommenders(critique-based, dialog-based)
- Hybrids of various techniques; we'll talk a little bit about the ways in which different recommenders can be combined to form one solid recommender that has some of the best properties of multiples

***

## [ 07. Tour of Amazon ]

### 7.1 Analytical Framework
- Dimensions of Analysis
    - Domain - products already purchased
    - Purpose -  to get me to re-buy
    - Recommendation Context - general browsing
    - Whose Opinions - my implicit purchase data
    - Personalization Level - personalized
    - Privacy and Trustworthiness - this is data we expect them to have
    - Interfaces - clustered suggestions
    - Recommendation Algorithms - we could speculate that they might pick items that are commonly depleted, that might have profitability, ... . They might even look at my purchase cycle.
- Dimensions of Analysis(This is people who bought this also bought, this is something you might buy in addition)
    - Domain - product
    - Purpose - add-on sales
    - Recommendation Context - shopping for a product
    - Whose Opinions - other shoppers who bought this
    - Personalization Level - ephemeral personalization based only on the current product
    - Privacy and Trustworthiness
    - Interfaces - set of recommendations
    - Recommendation Algorithms - a product association algorithm

***

## [ 08. Recommender Systems: Past, Present and Future ]
## [ 09. Assessment: Module Quiz ]
## [ 10. Introducing the Honors Track ]