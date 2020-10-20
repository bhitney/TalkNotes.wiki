# Analytics Immersion Workshop TTT
(formerly Analytics in a Day)

Welcome to the Analytics Immersion Workshop Train the Trainer (TTT). The goal of the TTT is to ensure the Analytics workshops you are hosting will be successful. This wiki serves as a quick reference to the presentation, includes updated information since the recording, and aggregates links for convenience.

## Oct 20, 2020 Resources:
* [Main content](https://partner.microsoft.com/en-us/asset/collection/analytics-in-a-day#/)
* [Slides for today](https://github.com/bhitney/TalkNotes/raw/master/files/Analytics%20Immersion%20Workshop%20-%2010-20-2020%20-%20short.pptx)
* [Overview (1 hour) of this session](https://aka.ms/analyticsimmersion)
* [Main meeting room](https://aka.ms/analyticsmainroom)
* [Breakout Room 1](https://aka.ms/analyticsbreakoutroom)
* [Feedback Survey](https://www.microsoftevents.com/profile/form/index.cfm?PKformID=0x11383300abcd)

Lab configuration:
* [Sign up Link](https://bit.ly/3nYfjt9)
* [GitHub repo, for reference](https://github.com/solliancenet/azure-synapse-analytics-day)

Use activation code ACTIVATE9278. This lab will expire later today (Oct 20).

### Whiteboarding Breakout Session

Use this scenario below for the Whiteboarding session.  We'll break up into teams depending on the size of the group. The first team will stay in the main meeting room, the second team will use the breakout room (links above).  In this whiteboarding session, you'll work as a team to design a solution around the following scenario.  We recommend one person share a screen to diagram/capture specifics using whatever tools you are comfortable with (Visio, Paint, Draw.IO, teams, notepad, etc.).  At the designated time, we'll regroup in the main room and share findings.

> WWI (Wide World Importers) is a wholesale novelty goods importer and distributor operating in the San Francisco bay area.  As a wholesaler, WWI's customers are mostly companies who resell to individuals.  These include specialty stores, supermarkets, tourist attraction shops, etc. All of WWI's customers are located in the United States.

> WWI's architecture consists of two on-premises databases: an OLTP for online/transaction processing, and a data warehouse for analytics.

> WWI wants to modernize their data warehouse in phases. The first stage will be to scale-out their existing data warehouse horizontally. The data warehouse migration will be from their on-premises WWI Data Warehouse to Azure Synapse Analytics. They like to reuse their existing ETL code (SSIS) and leave their source systems as-is (no migration). 

> For the second phase, WWI would like to re-engineer their data warehouse to accommodate larger data sets, semistructured data (CSV/JSON), and real-time ingestion of data.

> For the third phase, WWI would like to rewrite this process entirely from SSIS and is looking for recommendations on how to implement.


## General Resources:

The main content for the workshop can be found here, including slides and lab setup:

* [Analytics In a Day Main Content](https://partner.microsoft.com/en-us/asset/collection/analytics-in-a-day#/)

There are essentially 3 components to the workshop: presentations, design session, and hands-on. The content is flexible based on your event specifics.

For the lab, please reference this slide deck with instructions on requesting seats:

* [Lab Guidance](https://assetsprod.microsoft.com/mpn/en-us/analytics-in-a-day-lab-guidance.pptx)

Expect the lab to take roughly 90 minutes. This time can be modified if there are areas the workshop will focus on, such as notebooks, Spark, or other features in Synapse.

For more advanced hands-on content, see this What The Hack:

* [This Old Data Warehouse](https://github.com/microsoft/WhatTheHack/tree/master/019-ThisOldDataWarehouse)

The What The Hack is designed as a several day hands-on activity, although the time can be adjusted as necessary and the format modified to fit the needs of the group (over lunch breaks for a week or two, for example). 

Differences between the lab and What The Hack: Aside from time-frame, the primary difference between the two is the lab is intended as an introduction to the Synapse, allowing the participant to explore the Synapse environment and capabilities.  The What The Hack goes deeper and tackles a typical migration scenario of an on-premises SQL DW to the cloud.  This content is helpful for those looking to gain experience in migrating SSIS and ETL packages.

* [Partner Yammer Community](https://www.yammer.com/msuspartner/#/threads/inGroup?type=in_group&feedId=2930261)
