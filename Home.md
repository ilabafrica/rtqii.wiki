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
 1. Logbook
  - Positive agreement
  - Overall agreement
  - Positive percentage
  - Overall agreement (<95%, 95-98% and >98%) per programmatic area.
  - Overall agreement (<95%, 95-98% and >98%) by geographic region.
  - KHB vs. Determine filter function
  - Percentage invalid.
  - Chart drilldowns from general to specific

 1. M & E
  - Summary of levels of implementation for the main areas of interest.
  - Snapshot average score of all sites for each pillar.
  - Stage of implementation.
  - Domain responses breakdown.
  - Domain response chart.

 1. SPI-RT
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

# Standards

# Database Model