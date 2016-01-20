# HIV Rapid Test Quality Improvement Initiative
# Table of Contents
1. [Introduction](#introduction)
1. [Feature List (Current)](#feature-list-current)
1. [Standards](#standards)
 1. [General Programming](#general-programming)
 1. [Database](#database)
 1. [PHP Classes](#php-classes)
 1. [The views](#laravel-views)
 1. [HTML and CSS](#html-and-css)
 1. [Javascript](#javascript)
 1. [Github](#github)
 1. [Tests](#tests)
1. [Database Model](#database-model)


#Introduction
Between 2004 and 2012, over 159 million HTC sessions were provided with PEPFAR support using HIV rapid tests (RT). Working towards the elimination of new HIV infections under PEPFAR's Combination HIV Prevention strategy will require increasing access to and uptake of HTC and emphasizing efforts to ensure the accuracy of HIV testing. In support of these efforts, the Laboratory, HTC and PMTCT TWGs collectively proposed an HIV Rapid Testing Quality Improvement Initiative (RTQII), which has been approved by Ambassador Goosby. The RTQII aims to ensure the quality of HIV rapid testing and expand upon current in-country HIV rapid testing quality improvement work.

The RTQII is comprised of the following five key action areas:

Policy Engagement Create an enabling framework for policy development
Human Resource Increase cadres of qualified testers through training and certification
Proficiency Testing Programs Increase uptake and coverage and demonstrate impact
Standardized RegisterData Collection Tools Increase uptake and coverage and demonstrate impact Monitor the quality of testing
Post Market Surveillance Monitor the quality of new kit lotstest Kits
All seven selected countries, like all PEPFAR-supported ones, are presently implementing to some extent the different focused areas identified by this Initiative. However, because of inadequate engagements at national levels, insufficient resource allocations, coverage and consistency in rolling out quality assurance has been challenging. To this end, the RTQII will help synergize and leverage existing country resources and ensure long-term sustainability of the quality of HIV testing.

The RTQII indicators are developed to help monitor the implementation of activities and to demonstrate progress in strengthening country capacity to improve the quality of HIV testing. These indicators will help assess processes, outcomes and impact. They may not satisfy every country need and may not be designed to provide information on all aspect of the HTC program in country-specific settings. However, they can be adapted at the country-level to assess the impact of overall efforts geared toward improving the quality of HIV testing.

These indicators have been developed collectively by PEPFAR interagency technical working groups (Laboratory, HTC and PMTCT).

# Feature List (Current)
1. Customized ODK collect app
1. Checklist forms Designed
 - Logbook
 - M & E
 - SPI	
 - PT Enrollment tool
1. Ona Platform
 - Ona-Tablet Link
 - API 
 - Checklist forms
1. Hivqa system 
 - Logbook, M & E and SPI backbones.
 - User Management/ Access Controls: Users login/out in different levels; National, county, sub county etc.
 - System Configurations e.g. facility config, sites config, test kits config etc. 
 - Filling checklist questionnaires on board hivqa system
 - Data edits and system settings
1. Surveys
 - View collected data
 - Edit, delete collected data
 - Automated data duplication function.
 - Export and download collected data
 - Data Month changer auto function
1. Reports
 Logbook
  - Positive agreement
  - Overall agreement
  - Positive percentage
  - Overall agreement (<95%, 95-98% and >98%) per programmatic area.
  - Overall agreement (<95%, 95-98% and >98%) by geographic region.
  - KHB vs. Determine filter function
  - Percentage invalid.
  - Chart drilldowns from general to specific

 M & E
  - Summary of levels of implementation for the main areas of interest.
  - Snapshot average score of all sites for each pillar.
  - Stage of implementation.
  - Domain responses breakdown.
  - Domain response chart.

 SPI-RT
  - SPI-RT scores comparison per domain and overall score/level.
  - Levels comparison across SDPs for sites assessed.
  - Levels comparison across regions for sites assessed.
  - General pre-certification levels comparison for a given period of time.
  - Pre-certification levels comparison incrementally overtime.
  - Monthly performance comparison per domain.

1. Summaries
  - Data collection summaries by county, sub-county, facility, sdp and users.
  - Completed site check summaries.
  - Downloads and exports of processed reports and raw data.

1. Visualizations
  - Complete site check
  - Submission comparison over time.
  - Data collection summary/ Pie chart side to side drilldowns  for the three checklists 

[Back to Top](#table-of-contents)
# Standards

## General programming
1. All indices should zero based. e.g. if a **\<select>** element has sequential numeric values these would be from the series 0,1,2,3,...

[Back to Top](#table-of-contents)
## Database
1. Naming 
- table names, column names: all lowercase, use underscores to separate words e.g **sdp_id**, **facility_type_id**
- names with abbreviations may be treated differently 
  e.g. **targetTAT** makes more sense
- better long names that makes sense
1. Use of appropriate field type e.g. ‘**SMALLINT**’ instead of ‘**STRING**’ for age 
1. If a primary key is necessary on a table it should be the first column and should be named '**id**'. It should be unsigned.
1. When this id is referenced in another table (as a foreign key) it should be called '***tablename*_id**'
1. Table names are in the plural e.g. **sdps** instead of **sdp**
1. Create a migration file for every new table or change to a table. If necessary add the seed data using a separate file. See the [Migrations & Seeding section](http://laravel.com/docs/migrations) of the online Laravel guide.

[Back to Top](#table-of-contents)
##PHP Classes
This applies to Controllers, Models, migration and seeding classes, ...

1. Class names always begins with uppercase e.g. **CreateFacilityType**
1. When combining words every word begins with uppercase. Do not use underscores e.g. **FacilityTypes** as opposed to **Facility_types**
1. Method or Function names begin in lowercase and words join in uppercase e.g. **getFacilityTypes()**
1. Provide descriptive class and function comments before their definitions
1. Variable names  - begin in lowercase. Multiple words should begin in upper case e.g. **facilityType**
1. Better long names that makes sense e.g. **facilityType** instead of **facTyp**
1. Soft delete(s) preferable to hard delete(s)


[Back to Top](#table-of-contents)
##Laravel views
1. Using blade templating engine
1. All html elements in lowercase
1. Using bootstrap for css

[Back to Top](#table-of-contents)
##HTML and CSS
1. All CSS should be placed in an external stylesheet file (public/css/)
1. CSS class names should use hyphens when joining words e.g. ‘**user-image**’
1. Indent for readability in order of precedence e.g.
```css
  .form-group{}
  .form-group.actions-row{}
      .form-group > label{}
      .form-group .form-control{}
      .form-group .form-pane{}
          .form-group .form-pane label{}
```
1. Never use  !**important**;
1. CSS files should have categorised sections e.g. for user files, for general layout
1. Use contextual elements such as **\<strong>** and **\<em>** instead of **\<b>** or **\<i>**
1. Page layout should be done from the CSS file. Do not use **\&nbsp;** for spacing. If done properly there should be no need to use **\<br>** either.
1. Comments: Include the section name e.g.
```css
 /**
  * forms
  */
```
[Back to Top](#table-of-contents)
## Javascript
1. Using jquery
1. All javascript code should be in external files (public/js/)

[Back to Top](#table-of-contents)
## Github
1. Create an issue for each change you want to make.
1. Create a branch from the master for the same change. The branch name should be descriptive
1. Once fixed, create a pull request asking a specific person to review the feature.
1. Reviewed and approved features should be merged back to the master and the branch deleted.
1. There are config files that you want to change but don't want to commit, i.e `/app/config/app.php` and `/app/config/database.php` you can prevent yourself from accidentally commiting these files by doing `git update-index --assume-unchanged /path/to/file.ext` your changes will no longer be tracked. Read more [here] (http://archive.robwilkerson.org/2010/03/02/git-tip-ignore-changes-to-tracked-files/). 

[Back to Top](#table-of-contents)
## Tests
1. Every feature should have an accompanying test
1. A feature should pass all tests before it is merged into the master branch

[Back to Top](#table-of-contents)
## Feature check list

- [ ] Tests for the models and controllers where applicable
- [ ] Adding Access controls where applicable
- [ ] Updating the wiki with relevant info about the feature.

[Back to Top](#table-of-contents)
# Database Model