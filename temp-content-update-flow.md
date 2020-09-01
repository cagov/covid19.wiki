## Content Updates

|       |   Step      |  Crtical Todo  |
| ----------- | ----------- | ----------- |
| 1 | post edited in WordPress      | Should we continue to use WordPress?       |
| 2 | WordPress pings Pub FAAS   |         |
| 3 | Pub FAAS retrieves post from WP   |         |
| 4 | Pub FAAS sends text to translation vendor   | Separate translation code flow from rest of Pub FAAS, <br>Add unit tests, <br>Add logging of all sent/received posts in separate git repos        |
| 5 | Pub FAAS receives translated text from vendor   |         |
| 6 | Pub FAAS writes post to git as 11ty file   |         |
| 8 | github action builds 11ty site on every update   | build speed improvements        |
| 9 | Pub FAAS writes to both staging and prod by default   |   prod branch changes should be deployed to S3, <br>comprehensive end to end test suite should run, <br>      |
| 10 | Azure pipeline starts to build release artifact  |         |
| 11 | Azure release artifact triggers production pipeline   |         |
| 12 | Azure prod pipeline deploys to pre prod   |         |
| 13 | Azure prod pipeline runs smoke text on pre prod   | Test only tests for 200 response on homepage        |
| 14 | Azure prod pipeline deploys to prod west servers   | Should be flat file storage not servers    |
| 15 | Azure prod pipeline deploys to prod east servers   |         |
| 16 | Azure prod CDN expires in 10 minutes   |   Build should automatically clear CDN <br> but only after release reaches production <br> and only clear the updated urls      |

## Code updates

- Developers write code in their own branch off master
- When done push to remote branch
- Remote branch is also merged back to staging
- PR is opened for code review
- On PR approval code is merged to prod branch
- Any code checkin to prod branch enters above flow at step 6

## Static file updates 

The content team manages uploading binary files like pdfs

|       |   Step      |  Concerns  |
| ----------- | ----------- | ----------- |
| 1 | file uploaded to github repo in browser      | Team has to use file naming convention described here: https://github.com/cagov/covid-static Need to support content team on chromebooks/mac/win       |
| 2 | github action publishes to azure blob storage   | Has to checkout whole repo, takes a minute now but getting slower as repo grows        |
| 3 | File is available on files.covid19.ca.gov   |         |

## Changes underway with infra

- CDT is switching to akamai CDNs and plan to use that as code host for covid instead of Azure servers. This is wonderful because it removes SPOF, will still allow for code triggered purges