This project involves the design and implementation of a comprehensive data model for a social media platform similar to Instagram, utilizing PostgreSQL. It encompasses the entire database lifecycle, from architectural design to advanced analytical querying.

Project Overview
The primary objective of this project is to build a structured environment for social media data management. It focuses on advanced SQL topics, including complex queries, data modeling, and performance analytics.

Data Model Architecture
The database is structured around five core tables that define user behavior and content interaction:

Users: Acts as the central hub of the model, storing essential profile information such as unique IDs, names, verified emails, and contact numbers.

Posts: Represents content uploaded by users, linking each entry to a specific creator while storing captions, media URLs, and precise creation timestamps.

Comments: Facilitates interaction by allowing users to post text responses to specific content. This table establishes a three-way relationship between the comment, the post, and the commenting user.

Likes: Tracks engagement metrics by recording which users have interacted with specific posts.

Followers: Manages the social graph of the platform by tracking "follow" and "following" relationships between different user accounts.

Technical Capabilities
Beyond standard data storage, this project demonstrates proficiency in high-level database operations:

Advanced Analytics: Utilizes Window Functions to rank content popularity and Common Table Expressions (CTEs) to organize complex logic for follower and comment analysis.

Logical Operations: Implements Case Statements to categorize posts into tiers based on engagement volume or age.

Temporal Analysis: Features sophisticated date handling, including date casting and intervals to filter content by recency, such as identifying all posts created within the last month.

Complex Joins and Subqueries: Addresses intricate business questions, such as identifying users with zero followers or finding posts that have not yet received comments.

Analytical Insights
The project provides ready-to-use analytical frameworks for common social media metrics:

Engagement Tracking: Calculating the average number of likes per post and identifying high-performing content through aggregation and having clauses.

User Influence: Ranking users based on their post frequency and follower counts.

Cumulative Metrics: Tracking the growth of engagement over time using cumulative sum window functions.
