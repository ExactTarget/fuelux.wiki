# Using the datagrid

The datagrid can be connected to any source of data by creating a Data Source that responds to the `columns` and `data` functions.

## Data Source examples

#### Static data already available on page

See the [static data source we use for local testing](https://github.com/ExactTarget/fuelux/blob/master/sample/datasource.js) and [usage example](https://github.com/ExactTarget/fuelux/blob/8f192da91c3cfa06b76d3ca2de4156588540674e/index.html#L112-L138)

#### Data available through an AJAX call

See the Flickr API tutorial at http://dailyjs.com/2012/10/29/fuel-ux/

#### Advanced static data source with dot notation for nested properties

See Gist [NestedDataSource](https://gist.github.com/JoeHetfield/6239004) (thanks to [JoeHetfield](https://github.com/JoeHetfield) for the example)

#### Advanced AJAX data source with dot notation for nested properties

See Gist [NestedAjaxDataSource](https://gist.github.com/ceokot/6331117) (thanks to [ceokot](https://github.com/ceokot) for the example)

#### Hybrid data source supporting both static and AJAX data

See Gist [On-Demand AJAX DataSource for Fuel UX DataGrid](https://gist.github.com/btaylordesign/5381417) (broken) (thanks to [btaylordesign](https://github.com/btaylordesign) for the example) ( Mirror by alsoicode, https://gist.github.com/alsoicode/5381417 )