#Changelog
-----
* April 30, 2014 (version 0.7)
** Fix ObjectRenderer to properly filter class and metaClass properties (see [pull request 23|https://github.com/bmuschko/grails-google-visualization/pull/23]).
** Add support for Timeline and Calendar charts (see [pull request 22|https://github.com/bmuschko/grails-google-visualization/pull/22]).
* May 9, 2013 (version 0.6.2)
** Enable use of candlestick options (see [pull request 12|https://github.com/bmuschko/grails-google-visualization/pull/12]). 
* February 3, 2013 (version 0.6.1)
** Fixed HTML codec issues (see [pull request 11|https://github.com/bmuschko/grails-google-visualization/pull/11]). 
* November 11, 2012 (version 0.6)
** Internal cleanup (see [pull request 10|https://github.com/bmuschko/grails-google-visualization/pull/10]).
* October 14, 2012 (version 0.5.6)
** Added missing bar attribute to several charts.
* August 18, 2012 (version 0.5.5)
** Support forceIFrame parameter(see [GPGOOGLEVISUALIZATIONAPI-12|http://jira.grails.org/browse/GPGOOGLEVISUALIZATIONAPI-12]).
* August 12, 2012 (version 0.5.4)
** Support vAxes parameter (see [GPGOOGLEVISUALIZATIONAPI-11|http://jira.grails.org/browse/GPGOOGLEVISUALIZATIONAPI-11]).
* July 8, 2012 (version 0.5.3)
** Support for pattern property in NumberFormatter (see [GPGOOGLEVISUALIZATIONAPI-10|http://jira.grails.org/browse/GPGOOGLEVISUALIZATIONAPI-10]).
* May 26, 2012 (version 0.5.2)
** Added isStacked attribute for ComboCoreChart.
* May 17, 2012 (version 0.5.1)
** Provided support for marker style in GeoChart (see [GPGOOGLEVISUALIZATIONAPI-7|http://jira.grails.org/browse/GPGOOGLEVISUALIZATIONAPI-7])
** Upgrade to Grails 2.0.1 and Release plugin 2.0.0.
* January 29, 2012 (version 0.5)
** Added new visualizations: Bubble Chart, Stepped Area Chart.
** Allow all visualizations to use String data type for the attributes height and width (see [GPGOOGLEVISUALIZATIONAPI-5|http://jira.grails.org/browse/GPGOOGLEVISUALIZATIONAPI-5]).
** Allow all visualizations to use formatters (see [GPGOOGLEVISUALIZATIONAPI-6|http://jira.grails.org/browse/GPGOOGLEVISUALIZATIONAPI-6]).
** Provided taglib for Google JavaScript API import.
* December 3, 2011 (version 0.4.3)
** Ready event has to be defined before calling draw on visualization (see [GPGOOGLEVISUALIZATIONAPI-3|http://jira.grails.org/browse/GPGOOGLEVISUALIZATIONAPI-3]).
* October 2, 2011 (version 0.4.2)
** Ready event has to be defined before calling draw on visualization (see [GPGOOGLEVISUALIZATIONAPI-2|http://jira.grails.org/browse/GPGOOGLEVISUALIZATIONAPI-2]).
* August 27, 2011 (version 0.4.1)
** Updated core chart parameters (see Google's [release notes|http://code.google.com/apis/chart/interactive/docs/release_notes.html#72011]).
* May 20, 2011 (version 0.4)
** Added new visualizations: Geo Chart, Candlestick Chart and Combo Chart.
** Exposed visualization parameter to set API version. 
* May 17, 2011 (version 0.3.1)
** Updated core chart parameters (see Google's [release notes|http://code.google.com/apis/chart/interactive/docs/release_notes.html#v03212011]).
* March 20, 2011 (version 0.3)
** Updated core chart parameters (see Google's [release notes|http://code.google.com/apis/visualization/documentation/release_notes.html#v01172011]).
** Added Candlestick image chart.
* November 10, 2010 (version 0.2.4)
** Updated core chart parameters (see Google's [release notes|http://code.google.com/apis/visualization/documentation/release_notes.html#v11072010]).
** Improved String data type handling (see [GPGOOGLEVISUALIZATIONAPI-1|http://jira.grails.org/browse/GPGOOGLEVISUALIZATIONAPI-1]).
* August 26, 2010 (version 0.2.3)
** Updated core chart parameters (see Google's [release notes|http://code.google.com/apis/visualization/documentation/release_notes.html#08112010]).
* August 4, 2010 (version 0.2.2)
** Exposed visualization data JavaScript object (google.visualization.DataTable).
** Bugfixes: String parameters and cell labels needed to be escaped.
* July 8, 2010 (version 0.2.1)
** Added onmouseover/onmouseout events to treemap.
** Support for [dynamic loading|http://code.google.com/apis/ajax/documentation/#Dynamic].
* June 5, 2010 (version 0.2)
** Added new visualization Tree Map.
** Added image charts: Pie Chart, Bar Chart, Area Chart, Line Chart and Sparkline.
** Map now provides the Terrain type.
** Support for [cell object|http://code.google.com/apis/visualization/documentation/reference.html#cell_object].
* May 27, 2010 (version 0.1)
** Initial version.