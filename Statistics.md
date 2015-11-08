# Building statistics for shownot.es

## Fronted definitions under
https://github.com/shownotes/snotes20-angular-webapp/wiki/Statistics

## API Definitions
All definite definitions should go to https://github.com/shownotes/snotes20-restapi/wiki/API#apistatistics

## Interactive TimeLine-Plot for episodes and podcasts (@felipedsp)

* Should be implemented in
  1. https://shownot.es/archive/
  1. https://shownot.es/lk/

### Possible problems

* All episodes have a created_date but not a date
  * Date is the date where the episode was live (discovered by hoersuppe API)
  * Maybe we should use episodes numbers not dates as X on the graph

## Similarity of Podcasts and Episodes (@bratwurscht)

* Should be implemented in
  1. https://shownot.es/statistics/
  1. https://shownot.es/statistics/podcasts/episodes


## Wordclouds beside search (@bratwurscht)

* Should be implemented in
  1. https://shownot.es/archive/search/?q=foo 