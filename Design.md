Here are some design notes I've made. These need refinement!

## Stories

1. I want to be able to generate a canary account (non-existent. It plausible looking user account) for submission to a phishing site (or seeded somewhere). This is to be stored in a database along with information about when it was generated, who generated it, and where it was put.
2. I want a process which continually monitors authentication records for any attempts to authenticate with canary credentials. Any attempts should be logged for later analysis. An alert should be generated, as this is a very high confidence event. ** triggering of a canary itself isn’t an alert though
3. I want to be able to record ip addresses associated with known bad activity. Here should be stored in a database along with relevant metadata like when it was added, by who (or what process), why, and enrichment Information like autonomous system info
4. I want canary account triggers to automatically add source ips to the bad ip dataset. 
5. I want to record user accounts which have been compromised in a database, including metadata like when, method of access, suspected cause (if known).
6. I want to monitor usage of compromised user account ts to detect any potential anomalies which might indicate recompromise
7. I want to be able to run reports to summarise canary account activity over a time period
8. I want to be able to run a report to summarise and analyse bad up account activity over a period
9. I want to be able to run a report to 
10. summarise compromised accounts over a period
11. I want to be able to log phishing campaigns (phishing emails, urls, from addresses, smtp info, etc) in a database
12. I want to be able to log potential threat actor groups
13. I want to be able to associate phishing campaigns with potential threat actor groups
14. I want to be able to log information about malware campaigns
15. I want to be able to associate malware campaigns with threat actor groups
16. I want auth canary triggers to be summarised so I’m not spammed with alerts that aren’t actually actionable
17. When a bad ip is added because of an auth canary trigger, I want a summary of any other activity from that up for the last 48 hours. Any successful auths should generate an alert

## Key requirements

1. Simple to deploy (target users are analysts, not engineers)
2. Python with minimal dependencies

    a. File system based data store if practical, like SQLite so additional applications aren’t required
    b. If that isn’t practical, commodity data store like MySQL is preferred over MISP due to ease of install

3. Ability to interface to threat intel platforms (like MISP) to share indicators
4. Ability to be easily configured to use different data stores (eg sqlite, flat files, mysql database)
5. Ability to interface to different systems for monitoring auth logs (and other log sources) (eg elastic search, splunk, grep logs on disk)
