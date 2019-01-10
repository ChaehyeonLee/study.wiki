## [ 01. Introduction ]

### 1.1. Non-Personalized Recommendation은 어디서 사용하는가?
- 새로운 Users - 새로운 사용자에 대해서는 우리가 아는 것이 많이 없기 때문
- 간단하지만 beneficial
- Online communities around common displays(e.g. Reddit, Slashdot)
- Application & media where personalization is impossible

### 1.2. Weak Personalization
- User에 대해서 조금(Zip code or location, age, gender, nationality, ethnicity, etc) 알 때.
- This can be used for first-pass 'stereotyped' personalization
- Product associations allow recommendations based on current page/item/context

#### Q. > Which of the following is the best description of stereotype-based recommenders?
- A. > Recommenders that base their recommendations on groupings of people defined by attributes not directly related to consumption, such as age, gender, income, or geography. These recommenders aggregate implicit or explicit ratings according to these groups.

***

## [ 02. Summary Statistics I]

### 2.1. 예시: Zagat Guide
- 식당들에 대한 손님들의 review와 그들이 매긴 점수를 바탕으로 식당을 추천해주는 책자
- The "secret" formula
- Rating = {0, 1, 2, 3}
- Score = round(MEAN(ratings)*10)
- (Zagat was switching from 0-3 and 0-30 to 5-stars (using half stars) and an average (to the tenth of a star). Apparently the five-star scale wins! But the formula is the same.)

### 2.2. Breaking it Down
- Popularity is an Important Metric
- Averages Can be Misleading
    - Can adjust by summing % who like
    - Can adjust by normalizing user ratings(normalization addresses different rating scales)
    - May want to consider credibility of individual raters(history of ratings)
- More data is better ... to a point
    - Average, Count, Distribution

### 2.3. What's missing here?
- Who you are: 나는 유명한 노래를 찾고 싶지만, 아마 15살 중국 여자 아이들 사이에서 유명한 노래를 찾고 싶은 것은 아닐 것. Those songs might be dominated by people in China where there's a lot more people listening to music than there is in the US.
- Your context: 맥도날드에 가서 아이스크림을 주문하고 어떤 소스를 추천 하냐고 물어봤을 때, 케첩이 가장 유명한 소스라고 추천받고 싶지는 않을 것.

### 2.4. Back to Zagat
- Zagat Guide로 다시 돌아와서, Some early Zagat fan들은 이 guide가 계속 안 좋아지고 있다고 말한다. 왜 그럴까?
- Too many mediocre restaurants with good scores. Too many excellent restaurants with mediocre scores.
- It turns out what they mean by this is, we're seeing some sort of compression in the ratings
- What's happening here?
    - Self-selection bias; People only rate the restaurants they go to. 내가 작년에 간 식당이 마음에 들지 않았을 때, 나는 이번 해에 가지 않을 것이고 따라서 나는 이번해에 negative rating을 올리지 않을 것. 결과적으로 the score goes up.
    - Increased diversity of raters; Increased diversity means people have different tastes. And as you have that diversity the averages wash together. And that's why we'll be studying personalization

### 2.5. Some take-away lessons
- Non-personalized popularity statistics or averages can be effective in the right application. Need to understand relationship between average and user need; correct average
- In many cases it can be best to show multiple statistics.
- For ranking, one alternative to average is the percentage who score above a threshold(or below)
- Personalization would address many limitations of these non-personalized summary statistics.

***

## [ 0.3 Summary Statistics II ]

### 3.1. Simple Display Approaches
- Average rating / upvote proportion
    - Of people who vote, do they like it?
    - Doesn't show popularity
- Net upvotes(the upvotes minus the down votes) / # of likes
    - Shows popularity
    - No controversy
- % >= 4 starts ('positive')
    - the percentage of people who have rated it at least four stars(who've given it a positive rating)
    - It also deals somewhat with the fact that different users will use the rating scale in different ways. Some people might tend to rate things high, while others tend to use lower parts of the scales.
- Full distribution
    - which can be kind of complicated for users to process.

### 3.2. Goal of Display
- To help users decide to buy/read/view the item.

### 3.3. Ranking
- What do you put at the top of Reddit?
- What is at the top of the e-Bay search list?
- You don't have to rank by prediction

### 3.4. Why not rank by score?
- Too little data(rating을 한 사람이 한명인데, 5-star을 준 경우를 생각해보자)
- Score may be multivariate(histogram)
- Domain or business considerations
    - Item is old
    - Item is 'unfavored'

### 3.5. Ranking Considerations
- Confidence; How confident are we that this item is good?
- Risk tolerance
    - High-risk, high-reward
    - Conservative recommendation
- Domain and business considerations
    - Age
    - System goals

### 3.6. Damped means
- Problem: When you have few ratings, it's difficult to be confident that the average rating is accurate
- Solution: we just assume that, without any evidence, without any ratings, every item is average
- And then each rating is a piece of evidence that this particular item is not average, either it's good or it's bad
- And then in this formula, 'k' controls strength of evidence required  

<img src="https://github.com/ChaehyeonLee/study/blob/master/github_wiki_imgs/damped_mean_1.png" width="800">

<img src="https://github.com/ChaehyeonLee/study/blob/master/github_wiki_imgs/damped_mean_2.png" width="800">

### 3.7. Confidence Intervals
- Statistical inference provides means of computing confidence intervals, which is 95 % confidence intervals
- This interval narrows as you get more and more evidence
- Choice of bound affects risk/confidence
    - Lower bound is conservative: be sure it's good
    - Upper bound is risky: there's chance of amazing
- Reddit uses Wilson interval (for binomial) to rank comments

### 3.8. Domain Consideration: Time
- Reddit: old stories aren't interesting
    - even if they have many upvotes!
- eBay: items have short lifetimes

### 3.9. Scoring news stories
- Hacker News 라는 웹 사이트에서 사용하는 formula를 알아보자
    - they have a very clean simple formula to score things based on time

<img src="https://github.com/ChaehyeonLee/study/blob/master/github_wiki_imgs/hacker_news_algorithm.png" width="800">

- Net upvotes, polynomially decayed by age
- Old items scored mostly by vote
- Multiplied by item penalty terms
    - incorporate community goals into score

#### Q. > What is the purpose of the polynomial decay applied to the net vote count?
A. > To decrease the impact of later votes on highly-voted posts, allowing new but interesting topics to overcome older popular topics.

### 3.10. Reddit algorithm (c. 2010)
- treats the up votes and the time completely independently
- It just add two terms based on them

<img src="https://github.com/ChaehyeonLee/study/blob/master/github_wiki_imgs/reddit_algorithm.png" width="800">

### 3.11. Ranking Wrap-Up
- There are some theoretically grounded approaches(confidence interval, damping as well as putting in logarithms and exponential decay terms)
- Many sites use ad-hoc methods; that you put together to find something that works and experimented with it, and see if the the site looks like what you wanted to look like particularly if you have a team that exerts a strong deal influence of what the site looks like.
- Most formulas have constants(such as the gravity term used on hacker news), will be highly service-dependent
- Can manipulate for 'good' or 'evil'; to exert a lot of influence and control over exactly the kinds of things that show up. Or to more gently encourage certain behaviors or certain types of experiences on the site whether this is good or bad we're really depend on the reaction you get from the community. Some communities are going to go along more with the influence exerted by the site operator whereas others will be a lot more skeptical of overt manipulation
- Build based on domain properties, goals

### 3.12. Predict with sophisticated score?
- Theoretically a fine thing to do; Theoretically it's a fine thing to do to use say a damp mean in order as the aggregate preference that you show
- Be careful with transparency/scrutability (Be careful with how you present it. So it's not to confuse users)

### 3.13. Conclusion
- Sparsity, inconsistency, temporal concerns make data messy
- Simple scoring doesn't necessarily match the domain or business
- There are good ways to deal with this(decay, time, penalties, damping)
- We'll see more normalizations later


### 3.14. External Readings on Ranking and Scoring
- How Not to Sort by Average Rating
    - http://www.evanmiller.org/how-not-to-sort-by-average-rating.html
- How Hacker News Ranking Algorithm Works
    - https://medium.com/hacking-and-gonzo/how-hacker-news-ranking-algorithm-works-1d9b0cf2c08d
- How Reddit Ranking Algorithms Work
    - https://medium.com/hacking-and-gonzo/how-reddit-ranking-algorithms-work-ef111e33d0d9

***


## [ 04. Demographics and Related Approaches  ]
> We've looked at how to do non-personalized summary statistics as a way to generate recommendations. But when we looked at that we realized that the lack of personalization is something that can be a challenge. As a first step towards personalization, we're going to talk about demographics. And related approaches to loosely personalize if not to the individual then to some attributes of the individual.

### 4.1. Demographics: What and Why?
- Motivation
    - Popularity may not represent my tastes
    - I may be part of an identifiable cohort with different tastes
    - Including non-demographics that my be predictive

### 4.2. OK, But How?
- Start by identifying available demographics(and correlates)
    - Many will require processing or bucketing; e.g., Age is often divided into groups
- Then explore where your data correlates with demographics
    - Scatterplots, correlations, ...

### 4.3. If You Find Relevant Demographics
- Step 1: Break down summary statistics by demographics
    - E.g., most popular item for women, for men
    - maybe even factorial (e.g., most popular item for men aged 45-60)
- Step 2: Consider a multiple regression model(If you have multiple demographics that are interesting here); You tend to need a lot of data for this, But they give you the nice predictive models
    - Predict items based on demographic statistics
        - Linear regression for multi-valued(e.g., rating) data
        - Logistic regression for 0/1(e.g. purchase) data

### 4.4. Important!
- You need defaults for unknown demographics
    - May simply be overall preferences
    - May reflect expected demographics of newcomers
    - May be modeled separately
- If demographics are useful, getting data on users is key
    - Various sources of data, from advertising networks to loyalty club sign-ups and surveys
    - In some cases, demographics can be "predicted" from data.; e.g., Facebook, not only traditional demographics, but also in may cases, what's called psychographic data. Data about people's psyche including personality and behaviors.

### 4.5. The Power and Limits of Demographics
- In many cases, demographics work because products or content is created to reach them:
    - Television programs
    - Magazine articles and advertisements
    - Personal products
- Demographics fail miserably in number of cases.
    - In cases where the products really are cross-cutting. Some products need to appeal very broadly, and appeal to individuals across all demographics.(Products simply naturally appeal to different groups)
    - people whose tastes don't match their demographics!
- So, demographics are never going to be a perfect solution, even if they can sometimes be a valuable solution.


***


## [ 05. Product Association Recommenders ]
> In an earlier lecture, we talked about the fact that non-personalized recommendations lack context(sundae 아이스크림에 어울리는 소스로 케쳡을 추천하게 되는 예시). As we look today at product association recommenders, we're looking at the very specific context of a product or small set of products that a customer is currently looking at or consuming as our example of a way to constrain what's recommended.

### 5.1. Ephemeral, Contextual Personalization
- ephemeral: it's not long-lasting, it's for the moment
- contextual: it's tied to what I'm doing right now
- Personalized to "What you are doing"
    - Your current navigation is a reflection of your current interest
    - Does not reflect any long-term knowledge of your preferences

### 5.2. How to Compute?
- Version I: Manual Cross-Sell Tables
    - Generated by marketers to reflect perceived cross-sales or up-sales
- Version II: Data Mining Associations
    - What are we looking for?
        - Mostly likely to be bought in this context?
        - Most "extra-likely" to be bought in this context?

### 5.3. Start Simple
- Start simple: percentage of X-buyers who also bought Y; divide the counts ...
￼

<img src="https://github.com/ChaehyeonLee/study/blob/master/github_wiki_imgs/simple.png" width="70">  
  
  
- Intuitively right, but is it useful? What if X is anchovy paste and Y is bananas??
- Challenge - doesn't compensate for overall popularity of Y
- Imagine that we have 1 million market transactions, 800,000 of which include buying a chocolate bar at the check-out counter. We also have 200,000 transactions that include ice cream, and 100,000 of the ice cream purchases include a chocolate bar as well. That means that there is a 50% chance that an ice cream purchaser will buy a chocolate bar (which is pretty high, and may be the most-associated product). But there is also a ⅞ chance (87.5%) of buying a chocolate bar if the customer isn’t buying ice cream. Does that make it a good recommendation?

### 5.4. Bayes' Law

<img src="https://github.com/ChaehyeonLee/study/blob/master/github_wiki_imgs/bayes_law_1.png" width="200">
  
- Now, we look at how much more likely Y is than it was before:  

<img src="https://github.com/ChaehyeonLee/study/blob/master/github_wiki_imgs/bayes_law_2.png" width="85">  


-  "how likely am I to buy those bananas(Y) given that I just bought the anchovy paste(X)" versus "the probability of Bananas(Y) alone"
- If that ratio comes close to 1, then X didn't change anything.
- On the other hand, if I'm three times more likely to buy garlic, after I've bought anchovy paste, then I am to buy garlic without. Then suddenly I've come up with something where there's greater probability that it's relevant in this particular context. And that might be a better recommendation in some cases than just trying to sell bananas.

### 5.5. Other solutions
- Association rule mining brings us the lift metric:
￼
<img src="https://github.com/ChaehyeonLee/study/blob/master/github_wiki_imgs/other_solution.png" width="130">

- This looks at non-directional association
- More generally association rules look at baskets of products, not just individuals. And in fact recommenders can use baskets of products as well.
- example
  - Let's assume for the moment that X is ketchup and Y is ground beef.
  - If the probability of buying ketchup in a trip to the supermarket is 10%, and the probability of buying ground beef in the supermarket is 20%.
  - Then if we don't know anything else, and they were independent, the probability of the two, the product on the bottom, would be 2 %(10/100 곱하기 20/100 = 2/100이므로).
  - But it turns out people put ketchup on hamburgers a lot and so it may be that we find out the probability that both happen together is higher than that, maybe it's 8 %. Most of the time that somebody's buying ketchup they're also getting beef.
  - And much of the time that they're getting beef they're also getting ketchup.
  - If that were the case, that lift the 8% over 2%, a factor of four lift, says that these products are four times more likely to be purchased together than if they had no relationship to each other and were totally independent.


### 5.6. Some take-away lessons
- Product association recommenders use present context to provide more relevant recommendations
    - Current products; path; links
- Can compute product associations from prior transaction history
    - Balance between high-probability and increased probability
- Such recommendations can be targeted for additional or replacement purchases


***


## [ 05. Module Assessments ]
## [ 06. Non-Personalized and Stereotyped Recommenders Quiz ]
## [ 07. Programming Non-Personalized Recommenders with LensKit ]