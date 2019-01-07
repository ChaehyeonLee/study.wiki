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
- This is a strategy of waiting that comes from the field of information retrieval.
- Term Frequency * Inverse Document Frequency
- Term Frequency = Number of occurrences of a term in the document (can be a simple count)
- Inverse Document Frequency = How few documents contain this term
  - Typically, log(#documents / #documents with term)
  - The higher the number of documents that have this term, the lower the IDF value is.

#### 1.13. What does TFIDF do?
- Automatic demotion of stopwords, common terms
- Promotes core terms over incidental ones("core" here, means it appears frequently in your document)
- But where does it fail?
  - If core term/concept isn't actually used (much) in document(e.g., legal contracts)
  - Poor searches (other techniques for that)

#### 1.14. How does TFIDF apply to CBF?
- TFIDF concept can be used to create a profile of a document/object
  - A movie could be described as a weighted vector of its tags(details next lecture)
  - e.g., This book you just said that you like, well, it's very much about the Civil War, and a little bit about romance, and a lot about General Grant, and a little bit about Robert E Lee.
- These TFIDF profiles can be combined with ratings to create user profiles, and then matched against future documents

#### 1.15. Variants and Alternatives
- Some applications use variants on TF
  - 0/1 boolean frequencies (occurs above threshold)
  - Logarithmic frequencies (log(tf+1))
  - Normalized frequency (divide by document length)
- BM25(aka Okapi BM25) is a ranking function used by search engines:
  - Includes frequency in query, in document, number of documents, length
  - Variants with different weights: BM11, BM15, ...

#### 1.16. Actually much harder, as we said
- Phrases and n-grams
  - "computer science"!="computer" and "science"
  - Adjacency
- Significance in Documents
  - Titles, headings, ...
- General Document Authority
  - Pagerank(that's computed whether a document was authoritative based on whether other authoritative documents linked to it) and similar approaches
- Implied Content
  - This can often be the hardest thing. What if the document never mentions the thing it's about
  - Imagine that you want to find the schedule for the New York Yankees, and the schedule just said, "May 3rd, 4th, 5th at Chicago, May 7th, 8th 9th host Tampa Bay" and the words New York Yankees never appeared.
  - How could you find out that that's relevant? 
  - One way might be to look at the 'links' and the 'usage'
  - There's other ways to understand contents besides what's actually there.

#### 1.17. Take-Away and Moving Forward
- You should
  - Understand TFIDF and why it is needed
  - Also understand its limitations
- Next
  - Building and applying content profiles

#### 1.18. Learning Objectives
- To how to build content-based recommenders based on TFIDF concepts, including:
  - Computing vectors to describe items
  - Building profiles of user preference
  - Predicting user interest in items
- To understand key variants in implementing CBF recommenders, and their strengths and weaknesses

#### 1.19. Key concept: Keyword Vector
- The universe of possible keywords defines a content space
  - Each keyword is a dimension
  - Each item has a position in that space; that position defines a vector
  - Each user has a taste profile (or more than one) that is also a vector in that space
  - The match between user preference and items is measured by how closely the two vectors align
  - May want to limit/collapse keyword space(e.g., a common technique from natural language processing is "stemming and stopping"; Stemming means we're going to take words that have different endings but the same root, and collapse them together so that 'computing' and 'computer' and 'compute' are all one keyword.; Stopping is to say that there are stop words, phrases that are so common, they have no meaning, whatsoever in telling us about something. Words like 'the' and 'and'; Now if we have defined keywords we probably don't need to do stemming and stopping. But if we're getting our keywords from other public sources, we may need to precess that data to come up with useful keywords)

#### 1.20. Useful reference
- Vector Space Model (originally conceived for queries, indexing)
  - http://en.wikipedia.org/wiki/Vector_space_model
  - Salton, Wong, and Yang(1995) "A Vector Space Model for Automatic Indexing," CACM 18:11.

#### 1.21. Where choices come into play ...
- Representing an item through a keyword vector:
  - Simple 0/1 (keyword applies or doesn't)
  - Simple occurrence count
  - TFIDF, most commonly:
    - ```#occurrences in doc * log(#docs/ #docs with term)```
  - Other variants that include factors such as document length
  - Eventually, this vector is often normalized

#### 1.22. Consider the movie/tag case ...
- Do we consider tags to be yes-or-no?(TF)
  - Actor(we don't really get a measure for how much "Tom Hanks" a movie has)
  - Descriptive(is how often a tag is applied a proxy for how relevant/significant the feature is? - yes)
- Do we care about IDF?
  - Actor(are infrequent actors more significant than start?-no)
  - Descriptive(is "prison scene" more significant than "car chase" or "romance"?-there it might be. if I like a couple of movies with prison scenes and I realize there's just not that many prison scene movies. That might be a better determiner of my taste than that I liked a movie that's romance, because there's lots of romances. And maybe each of those romances I liked, I liked for some other reason too, like the fact that it had a car chase.)

#### 1.23. From items to User Profiles (1)
- Vector Space model represents user preference as a single scalar value for each dimension(for each key word or term). That means that there's no difference between 'liking' and 'importance'
  - Works well in some applications(query terms: If I like articles about football, that makes them more importance in my query.)
  - Not as much in others(I like Hollandaise sauce a lot, but don't actually care much if it is in a dish I'm ordering)
 - Consider how this may play out with movie keywords ... or news ...
- How do we accumulate profiles?
  - Add together the item vectors?
    - Do we normalize first?
      - Do we believe an item with a more populated vector is more descriptive of preferences? Then maybe no.
      - Do we think all items should be the same weight? Then maybe yes.
    - Do we weigh the vectors somehow?
      - Could use ratings for weight ...
      - Could use currency, confidence ...
- How do we factor in ratings?
  - Simply unary - aggregate profiles of items we rated without weights
  - Simple binary - add positives and subtract negatives?
  - Unary with threshold - only put items above a certain rating into our profile (but all likes are equal) - we often think 3.5 in MovieLens
  - Weight, but positive only - higher weight for things with higher scores
  - Weight, and include negative also - negative weight for low ratings (normalize rating scale, so your average rating is zero and use the weight associated with the normalized ratings)
- How do we update profiles (new ratings)?
  - Don't - just throw away the profile and recompute it each time (wasteful)
  - Weight new/old similarly - keep track of total weight in profile and mix in new rating (linear combination)
    - we might need a special case if you change your rating; subtract old
  - Decay old profile and mix in new(e.g., may decide that profile should be dominated by most recent movies - formula might be 0.95 * old + 0.05 * new, in normalized form)

#### 1.23. Computing Predictions
- Prediction is the cosine of the angle between the two vectors (profile, item)
- This is the dot-product of normalized vectors, or if you prefer, the dot product divided by the product of the two lengths
- Cosine ranges between -1 and 1(0 and 1 if all positive values in vectors) - closer to 1 is better.
- Top-n, or scale for rating-scale predictions.

#### 1.24. Strengths of this Approach
- Entirely content-based
- Understandable profile
- Easy computation
-Flexibility - can integrate with query-based systems, case-based approaches

#### 1.25. Challenges
- Figuring out the right weights and factors
  - Is more _more_, or just reiteration of the same
  - How to deal with ratings

#### 1.26. Limitations
- This is a highly simplified model, cannot handle interdependencies
  - I like Sandra Bullock in Action movies, but Meg Ryan in Romantic Comedy movies
  - I like comedies with violence, and historical documentaries, but not historical comedies or violent documentaries

#### 1.27. Take-aways
- Content-based filtering based on assessing the content profile of each item; can be done from metadata or user tagging
- User profiles built by aggregating profiles of items rated/consumed, possibly with a weighting scheme
- Evaluate unrated items by matching item profile against user profile: vector cosine


## [ 2. Advanced Content-Based Techniques and Interfaces]
#### 2.1 Entree Style Recommenders -- Robin Burke Interview
- Q > Which of the following is the best explanation of how Entree’ would handle navigating from one restaurant by changing the cuisine type to another cuisine? For example, suppose I was browsing Burger King (not really an example) and decided I liked it, but wanted Mexican food.
- A > It would create an imaginary restaurant just like the first restaurant, but in the new cuisine type, and then use case-based reasoning techniques to find the most similar restaurants in the database.

#### 2.2. Case-Based Reasoning -- Interview with Barry Smyth
- Q > What is the basic idea behind case-based reasoning?
- A > The case-based reasoning is essentially a form of memory-based reasoning. The idea is to try and use past problems and their solutions to solve new problems.
- Q > Suppose we were trying to build a system to help diagnose a target patient with an unknown illness based on lab tests, measurements, and other data from a medical record. Which of these would most clearly be a case-based reasoning approach?
- A > A system has a library of medical records and diagnoses and that looks for and retrieves a set of other patients with records most like that of the target patient. It can then report on what diagnoses those closely-matching patients had.

#### 2.3. Dialog-Based Recommenders -- Interview with Pearl Pu
- Q > What are the critiquing-based recommender systems?
- A > In critiquing-based recommender systems, users are welcome to provide feedback, which call them critiques, on the recommended items. And this dialog style is in contrast to the traditional motto where users receive recommendation in one interaction.

#### 2.4. Search, Recommendation, and Target Audiences -- Interview with Sole Pera
- Q > What is the relationship between search and recommendation
- A > Both address a real information need of the user and they share a common step. Like understanding what the user needs, and then being able to find relevant resources. And the main difference is what triggers that information need. In search, the user knows what he wants. On the recommender, the recommender tries to kind of think ahead and say, what would this user need? And try to come up with resources or ideas or items or products that the user haven't thought of.

#### 2.5. Beyond TFIDF -- Interview with Pasquale Lops
- Q > What factors have led to the increased incorporation of content-based techniques into recommendation?
- A > 
  - 1. The increased availability of content information through social tagging and reviews. 
  - 2. The increased availability of semantic relationship data through Wikipedia, BabelNet, etc. 
  - 3. The desire to overcome the limitations of collaborative techniques such as the lack of meaningful explanations.