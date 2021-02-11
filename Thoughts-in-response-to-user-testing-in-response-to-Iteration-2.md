These are some thoughts I've had having seen the [User Testing Report](https://github.com/nationalarchives/ds-etna-explorer/blob/main/user_research/iteration_two_user_testing_report.pdf) circulated yesterday. It begins with some questions about the extent to which our data can support some of these recommendations and goes on to pose some questions about the overall direction of Explorer. 

## Additional entry points 

There is a recommendation to provide multiple entry points:

> “time, geography, subject, as well as popular or trending content”.

Some thoughts here are: 

1. Which of these entry points do we have sufficient data about to provide a meaningful entry point and good user experience?
2. We'd need to do some thinking around the meaning of ‘popular’ and ‘trending’ in this context

## Result organisation and sorting

There is a recommendation for the results page to

> “At a minimum organise content by date – left to right, or by relevance with the most important documents at the top”. 

Some thoughts here are: 

1. I’d like to better understand relevance and importance in this context (I’m wondering specifically: if ranking by relevance might be problematic, and; how far the data would be able to support a user experience based on the relative importance of documents).
2. Sorting by date needs some thought and explanation because a given item will often have a date range, rather than a specific date.

## Page organisation

There is a recommendation about layout:

> “Consider moving the filters to the right or left hand side of the page so there is more space vertically.” 

Having looked at the current prototype there is only a 'desktop' view. This recommendation reveals the need to start including mobile, tablet and desktop designs for future iterations. Because we are in Beta now each iteration should not be considered 'done' until layout/interaction requirements for different devices are reflected. We should also be including these in user testing. 

## Relevance to time period

There is a recommendation that:

> “the results within a time period or category must be relevant. Only include results that fall within the time period and ensure that any record metadata that is shown within the results-set aligns with the time period”. 

My understanding - which might be wrong - is that many archival items can inherit their start and end dates from higher up in the archival hierarchy. This sometimes leads to items spanning a broad time period and therefore appearing to be in the wrong place (and potentially spanning multiple time periods). I’d like to understand if the data will allow us to meet this recommendation.

## User friendly record titles

There is a strong recommendation about record titles: 

> “Users will be unable to explore the archives unless we provide clear, concise and descriptive record titles. As long as titles are hard to understand and contain catalogue references, the archives will be perceived as for internal and expert use.”. 

This recommendation touches on what might be a fundamental issue with the current direction of Explorer. A lot of the information about a given item in the catalogue lies ‘in the paths’ - in the archival description at each level - not just at the leaves. It might therefore be that the record title has been crafted to reflect this (and avoid redundancy). For this reason it is sometimes the case that a record title might seem meaningless unless viewed in the context if its place in the hierarchy. I'm not sure that there a way to fix this that doesn’t involve manually creating every human readable record title we need. But others will be better placed to speak about this.

# The broad direction of Explorer in light of these recommendations

Given the questions raised by the recommendations and the needs of the target audience for Explorer (i.e. people who are not expert in archives), I wonder if the focus on providing a quick route to the catalogue descriptions of items in the catalogue is best. 

For example, might it be better for users if Explorer perhaps: 

* Presented a more curated experience which makes use interpretive content to lead users into key items in the collection. This might make use of theme approach we have used in exhibitions before (see https://www.nationalarchives.gov.uk/museum/ as an example) 
* Focussed on providing entry points to collections (rather than items) within the archive. For example: rather than the journey being ‘home page’ to ‘time period’ (or category of some kind) to ‘key items’, might it be better for the journey to be ‘home page’ to ‘time period’ (or category of some kind) to interpretive content about a relevant ‘key collection’ and only then to the key items themselves.

