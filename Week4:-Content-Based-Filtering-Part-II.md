## [ 01.Content-Based Recommender Spreadsheet Assignment ]
- The whole point of content filtering is to build up a profile of the things that somebody likes or doesn't like. And use that to help recommend or predict their liking of other items.
- Dot product(=inner product;내적) -> e.g., how much does user one like baseball?
  - ```=SUMPRODUCT(baseball_column, user1_column)```
- Multiply(Dot Product) 'row of tastes' against 'each document row'-> Which articles are better or worse, based on that taste profile.
- ```CORREL(document1_row, document2_row)``` -> how similar document1 and document2 are.
- Assignment Part 1: First, you will build a very simple profile of user preferences for attributes. In this profile, you’ll count the total the number of positive and negative evaluations associated with each attribute, and create a profile with the total score for each attribute for each user.
- Assignment Part 2: normalize each row to be a unit length vector. We can do this in two steps:
  - 1. Count the total number of items in the row (you can do this via SUM or COUNT function).
  - 2. Divide each value by the square root of that number of items.
- Assignment Part 3: We’re going to include an IDF (inverse document frequency) term into our equation.
  - 1. Start with your spreadsheet from part 2. Add a row that shows 1/DF where DF is the number of documents in which each content attribute occurs. 
  - 2. Next, update your prediction formula to do a three-way dot product: document vector * profile * IDF 

## [ 02. Quiz on Content-Based Filtering ]
## [ 03. CBF Programming Assignment ]
## [ 04. Broad Topics ]
### 4.1 Objectives
- Develop a unified model and notation for
  - Rating prediction (scoring)
  - Recommendation
- Integrate this with search and context-aware computing
- Answer: how does search relate to recommendation?

### 4.2. Review of Recommender Tasks
We've looked at 2 key tasks:
- _Predict_ how much a user will like an item
- _Recommend_ items a user might like  

Often, we do recommendation by just recommending the top predicted items, but not always.

### 4.3. Scoring Items  
Mathematically, we can think of prediction as a _scoring_ function: s(i;u)  
Computes the _score_ of item _i_ for user _u_.  
This is the heart of many recommenders.  
Even recommenders that don't just recommend the top-scored items often start by scoring items and then doing some kind of a modification or manipulation on top of those scores.

### 4.4. Expanding Scoring  
What about  
- Current context (at the theater, 11:30 AM on the streetcorner)
- Query terms (search)  
Question often arises: how does search relate to recommendation?
- One way we can do that is by expanding the definition of our scoring function.

### 4.5. Full Scoring Function
```s(i;u,q,x)```  
- i: the item to score
- u: the active user
- q: the user's query
- x: the current context  

Different systems use different variables  
  
- s(i;u) traditional recommender  
- s(i;q) traditional search  
- s(i;u,q) personalized search : this takes into account a query and the user's history
- s(i;u,x) context-aware recommender : This takes into account the user and some context attribute
- s(i;u,q,x) context-aware personalized search (Google, Bing) : This takes into account the users history, the search query they entered, as well as contextual variables such as their location.

### 4.6. Computing s
- Much of what we do is compute _s_
- Content-based filtering: compute from use taste profile
- Demographic: compute from user demographics + segmented preferences
- Association rules: compute from context of currently-displayed item
- Collaborative: compute from user preferences and community preferences

### 4.7. Scoring to Recommendation
- Likewise, we can define an ordering function to produce recommendation lists:  
```O(I;u,q,x)```
- Like _s_, but takes a set of items _I_ and orders them instead of scoring a single item.

### 4.8. Basic Top-N Recommendation  
```O(I;u,q,x)``` is defined by:
- Score each item _i_ ∈ _I_ using s(i;u,q,x)
- sort items in decreasing order of score
- Truncate after _n_ items

### 4.9. Tweaking Top-N Recommendation  
Variations of O(I;u,q,x) may choose other orders:  
- Diversity top-N to avoid too much similarity
- Re-prioritize top-N to promote high-value items  

So, the top-N is not necessarily the N highest scores

### 4.10. Extended Recommendation  
An ordering may also depend on the number of items desired:  

```O(n,I;u,q,x)```  

- Some recommenders may produce different top-5 and top-10 lists!  
- So we can extend our recommendations by including that parameter N as a parameter of the order to recognize the fact that the order might be different depending on what's in the destination.
  - Is this a ten item-list, a five-item list or maybe even a single-item coupon, that I'm printing at the register?  

### 4.11. Wrap-Up
- Recommendation can conceptually integrate with search and context-awareness
- We'll be using this notation throughout
- Rest of specialization will have more ways of computing these functions
  - Individual algorithms
  - Hybrids compose _s_ and _O_ from subsidiary scoring and ordering functions