## Creational Patterns

The Fetcher container (Python) implements a reusable [get_db() method](https://gitlab.socs.uoguelph.ca/cis3760f24/aquametric/waterwize/-/blob/main/fetcher/database.py?ref_type=heads) (line 22). Although this method doesn't currently produce objects of different types dynamically, it does have the capability to do so (if it was ever required). That is, it doesn't currently 'produce' a number of different objects, but could be iterated on to do so.

The get_db() method can be called and returns a single-use database context. Its usage can be seen [here](https://gitlab.socs.uoguelph.ca/cis3760f24/aquametric/waterwize/-/blob/main/fetcher/main.py?ref_type=headson) on lines 69, 150, 173, 201, 206, and 211. Currently, each usage expects a context into the same database. This is required for the application, since only one database currently exists. However, given a scenario where a new database was created (perhaps one for air emission data and another for stream sample data, just as an example), a developer would not need to modify every single usage of the get_db() method. Instead, they could modify the get_db() method itself, to return a database context to the required database. In other words, by following the Factory pattern, the get_db() method could be modified to allow access to any number of database without having to modify the existing database accesses.

In order to implement these changes, the application would need to be expanded to include different classes for each database. These classes would look very similar to the existing database.py file. Then, the existing get_db() method would be updated to simply return one of the many database classes (that would each have a context into their database), based on the input to the get_db() method. As example pseudocode:

```py
get_db(string db):
    if db == "air":
        return new air_db()
    elif db == "stream":
        return new air_db()
    ...
```

This implementation of the Factory pattern improve the flexibility of the Fetcher significantly.

## Structural Patterns

One of the user stories that was planned for our application, but not implemented, was a method of finding correlation between types of emissions (air emissions and wastewater discharge). For example, a question that a user could ask is: "Is wastewater discharge always significant in areas that have exceedances in air emissions?". Implementing the responses to these kinds of questions was out of scope for this course, but would have been done through numbers and graphs.

Given that the data service itself contains no information regarding a correlation, the numbers and graphs are things we would have calculated ourselves. The calculations would have also been based on user inputted filters, such as date ranges. The point of this is that these calculations would have involved a number of steps. In addition, the calculations would have needed to be done for both streams and sites/facilities. Doing these calculations as part of any existing marker classes would not have fit the single responsibility principle, and they also would not belong to the model classes.

Instead, the Facade pattern could be implemented. First, new classes would have to be introduced for the streams and sites/facilities, that represent statistical data about a stream or site/facility, rather than the thing itself. These classes would have methods for computing 'correlation' given a set of filters. Something generally like:

```py
Class MarkerComputationFacade
    compute_correlation(Site site, Stream stream)
        get_data()
        calculate_averages()
        compare_data()
        return data
```

And perhaps a `generate_graph()` method.

The correlations could then be computed without having to worry about calling each method in sequence correctly. The method of computing the correlation could also be changed in this one class, rather than having to change it everywhere the computations are done.

## Behavioural Patterns

The Iterator pattern would be very suitable in the frontend of our application. Currently, we have two main sets of pins/markers (on our map): streams, and factories/sites. These are handled completely separately, in the [StreamSourceMarkers](https://gitlab.socs.uoguelph.ca/cis3760f24/aquametric/waterwize/-/blob/main/frontend/src/components/StreamSourceMarkers.tsx?ref_type=heads) and [AirQualitySourceMarkers](https://gitlab.socs.uoguelph.ca/cis3760f24/aquametric/waterwize/-/blob/main/frontend/src/components/AirQualitySourceMarkers.tsx?ref_type=heads) classes. These classes do not implement a shared Marker interface. This isn't ideal for all situations, as they do share some similarities. For example, they both have a 'reading' of some sort (samples and contaminants, respectively), along with units, maximums, and minimums. Although not implemented, a plan was to be able to filter through both of these sets based on some common factor (which would require iterating through them).

In order to implement the Iterator pattern, there would first be a prerequisite to relate the StreamSourceMarkers and the AirQualitySourceMarkers classes through an interface (MarkerInterface, for example). The iterator would be designed to iterate over the shared properties, such that we could fetch all markers that match certain criteria (for example, only markers in a specified time range). Using a MarkerIterator class would be ideal, since having a unique iterator for each type of marker would result in unnecessary duplicated code.

In addition, I feel the Observer pattern would also suit the frontend very well if we were to implement some kind of live update feature. For example, the frontend could update the data every twenty-four hours, which would notify the marker classes (mentioned above) that a change has happened, and they are outdated.