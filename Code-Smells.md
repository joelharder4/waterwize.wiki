# **Frontend**

# 

# **Backend**

The backend currently includes model classes, for every kind of data set the application requires fetching from. The application does not do any data insertion with these models, as it is currently designed as a read-only application. See [here](https://gitlab.socs.uoguelph.ca/cis3760f24/aquametric/waterwize/-/tree/main/backend/src/main/java/com/waterwize/model?ref_type=heads) for the models. 

The issue with this design is closely related to refactoring. In the event that the application was to be expanded, to allow data insertion, the code of the application would have to change behaviour (therefore, not really 'refactoring') in order to allow this. The reason refactoring while keeping behaviour would not be possible is because some of the model classes do not represent the database tables in an exact manner.

For example, the [Exceedance class](https://gitlab.socs.uoguelph.ca/cis3760f24/aquametric/waterwize/-/blob/main/backend/src/main/java/com/waterwize/model/Exceedance.java?ref_type=heads) models the exceedance table in the database. The database contains 16 columns for an exceedance entry. The model only contains 15 elements. The 'lastUpdated' field is missing. For the purposes of the application right now, that is fine. The lastUpdated field is never used. However, if we were to need to insert data into the exceedance table, the current model in the Backend can't support that. And since the model can't support that, it would need to be changed, causing changes in the frontend as well. These cascading changes should not happen while refactoring.

The solution to this issue is to separate the model classes from the data retrieval objects. The DTOs should represent database tables in an exact manner, and some logic should be introduced to transform between DTO object and model objects when required. For example, fetch an Exceedance DTO, and then transform that into an Exceedance model by removing the 'lastUpdated' field. 

In this solution, a DTO would be made for every existing model (there are eight of them). After they were implemented, the application could be extended to allow data insertion without making any breaking changes to existing features.

# **Fetcher**

This code smell was found in the geocoding.py file in the fetcher container, on line 59. In SonarQube, this code smell was flagged as a maintainability issue.

* [File Link](https://gitlab.socs.uoguelph.ca/cis3760f24/aquametric/waterwize/-/blob/main/fetcher/geocoding.py?ref_type=heads)
* [Merge Request](https://gitlab.socs.uoguelph.ca/cis3760f24/aquametric/waterwize/-/merge_requests/36 "Identifying and Fixing Code Smell in Fetcher")

<span dir="">![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXdPHumfPrgqVg95VUjEMTRlMLrheFl7rwhWxSY4z5XhxgGxShzdgpaOItIWTAwjR_EXYkL5WAvjAQytyx-p79uCNxVQiyfwKPo1Okcq_BQfyGDoiWIgrDleLpeaQYIK25gUnRr6HQ?key=-Su0QLXK2isZid5oOYSeOXxk){width="712" height="165"}</span>

This was flagged as a code smell due to the fact that the result variable will never equal `None` because of how `request.get()` always returns a `Response` object. To fix this code smell, simply remove the redundant statement.