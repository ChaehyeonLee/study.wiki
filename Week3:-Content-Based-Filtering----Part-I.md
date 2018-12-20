## [ 1. Content-Based Filtering Using TFIDF ]
The key ideas
- Model items according to relevant attributes
- Model or reveal user preferences by attribute
- match those together and...Voila! We have a recommender
  
#### 1.1. Learning Objective  
- After completing this module, you should be able to:
- To understand the range and value of content-based approaches to recommendation
  - Pure information filtering systems
  - Case-based reasoning systems
  - Knowledge-based navigation systems
- Identify situations in which content-based filtering does or does not work well
- Build vector models representing user preferences and item expression in terms of keywords, tags, or other attributes
- Compute recommendations and predictions using TF-IDF and cosine similarity algorithms
- Understand, explain and apply data normalization in content-based filtering
- Understand and be able to explain the TF-IDF algorithm, and in particular the potential problem that the IDF weighting component is intended to fix
- Complete a programming project using the LensKit toolkit --specifically the implementation and customization of tag-based content-based recommendation(Honors Track)

#### 1.2. Content-Based Filtering
- Key concept: building a vector of attribute or keyword preferences
- Example: Krakatoa Chronicle -> This is a personalized newspaper, done by a group of students to illustrate the power of the world wide web

#### 1.3. Wide range of Possibilities
- User could build own profile(awkward)
  - But allowing user to edit a profile can be valuable
- Infer profile from user actions
  - Read, Buy, Click
- Infer profile from explicit user ratings
  - How to map from item preference to attribute preference
- We merge actions/explicit into infer from ratings(explicit and implicit)

#### 1.4. How to build preferences?
- Let's start with the idea of a set of "keywords" that users may like, dislike, or not have an opinion on
- We could simply count the number of times the user chooses (or fails to choose) items with each keyword
- Or we can get more sophisticated(and we will)

#### 1.5. How to use preferences
- Given a vector of keyword preferences
  - Do we just add up likes and dislikes?
  - Can we figure out which keywords are more and less relevant?
- Forward reference: TFIDF(Term Frequency Inverse Document Frequency)
  - This looks at the question of how important or how frequent is this description in the current product? But also how often does it occur across our entire set?
  - for example, when I'm looking at a blue cotton shirt, blue and cotton are pretty popular. They're pretty descriptive here. But if you added something that was much less frequent, so it came with a clerical collar(성직자용 목 칼라). It's not a very common thing. And it's very descriptive of this shirt. That's probably the salient feature.

#### 1.6. Case-Based Recommendation
- The concept:
- Structure a database of cases around a set of relevant attributes (e.g., camera price, zoom, pixels)
- Query based on an example or attribute query, and retrieve relevant cases
- Open issue: Many ways to structure interaction

#### 1.7. etown's Ask Ida
- No longer exists(old screenshots)
- Uses an interview process to elicit preferences over attributes
- Uses preferences to recommend products
- Uses recommendation as a point to elicit further preferences, so that you could continue to iterate towards what you're really looking for.
- Note: not intended as permanent preference modeling.
  - just transactional. "You come in, you need help right now. Tomorrow you might be looking for something else."
  - in that way, it differs a lot from the typical content-based filtering.

#### 1.8. Knowledge-Based Recommender
- Case-Based Example with Navigation Interface
- FindMe Systems( e.g., Entrèe)

#### 1.9. More Generally
- Case-Based Approaches(Knowledge, Database, etc.) are often most for ephemerally-personalized experiences
  - Shopping - suggest similar relevant items
    - Compare with collaborative - suggest items that are co-purchased or co-browsed
  - Content - suggest similar stories
- Case-Based recommendations are often easier to explain to the user

#### 1.10. Challenges and Drawbacks
- Content-Based Techniques in general ...
  - Depend on well-structured attributes that align with preferences (consider recommending paintings, music)
  - Depend on having a reasonable distribution of attributes across items (and vice versa)
  - Unlikely to find surprising connections(e.g., chili peppers or lemon with chocolate)
  - Harder to find complements(보완물) than substitutes(대체물)


Q. > So, which of the following would be challenging domains for which to build a good content-based recommender?  
- [X] Recommending a pattern of silverware to purchase  
Correct  
This is challenging because while there are a few attributes that might help narrow choices (price, material), in general there aren’t good categories describing the patterns themselves, just names that are not often reused from brand to brand.

- [X] Recommending books to give as a gift to the best man or maid of honor at your wedding  
Correct  
This is a bit of a trick question. There are lots of attributes for books, and indeed plenty of recommenders that do a good job with content-based techniques. But in this case, the problem is that you’re buying for someone else. It is hard to build a recommender without substantial input data (ratings or lists of the books your best man or maid of honor has liked and disliked).

- [X] Recommending family photos from within a personal collection  
Correct  
This is probably hard because most personal collections don’t have much content data annotating the photos. If your collection has tags, labels, or a system to automatically apply them, maybe content filtering would work.

- [ ] Recommending people for a date  
Un-selected is correct 

#### 1.11. The search problem ...
- The motivation behind TFIDF came form the problem of searching.
- Why do primitive search engines fail?
- What would a primitive search engine do?
  - Return all documents that contain search terms?
  - More frequent occurrence ranked higher?
- At a minimum, need to consider two factors
  - Term frequency may be significant
  - Not all terms equally relevant
    - the word "the" appears in an amazingly large number of English language documents, and so if you had the choice between a document that had the word "the" 200 times and "civil" once and "war" once, and a document that had the word "the" once and "civil" and "war" 50 times each. You wouldn't say "well, 200 is better than 101", you'd say "Civil War" more important than "the". And, in fact, "civil" is more important than "war" perhaps, if you're coming down to individual terms.
  - We'll formalize that with the concept of TFIDF weighting.

#### 1.12. TFIDF weighting


## [ 2. Advanced Content-Based Techniques and Interfaces ]