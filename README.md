📸 Instagram Database Simulation Project 🎉
Welcome to the Instagram Database Simulation Project! This project takes you behind the scenes of how a simplified Instagram database works. From managing users and their posts to tracking likes, comments, follows, and even photo tags, this database has it all. It's like creating your own mini-Instagram, minus the addictive scrolling! 🚀

✨ Features
This database can do the following:

User Management: Keep track of all users with unique IDs, names, and profile information. 👥
Photo Collection: Store all the snapshots, captions, and timestamps of when they were uploaded. 📷
Followers & Following: Manage who’s following who. 🫣
Likes: Track who’s double-tapping on which photo. ❤
Comments: Save all the witty, supportive, or random comments users leave on photos. 🗨
Tags: Users tagging their friends or influencers tagging brands? All in the database! 🏷
Photo Tags: Identify which photos are tagged with specific keywords like #ThrowbackThursday or #NoFilter. 🔖
🔧 How It Works
This project uses a relational database model to organize Instagram-like data efficiently.

Tables
Users: user_id, name, bio
Photos: photo_id, user_id, upload_date, caption
Follows: follower_id, followee_id
Likes: user_id, photo_id
Comments: comment_id, photo_id, user_id, comment_text
Tags: tag_id, tag_name
Photo_Tags: photo_id, tag_id
Tasks Performed
🚀 Who’s Insta Famous? → Find the user with the most followers
❤ Most Loved Photo → Identify which photo got the most likes
🗨 Comment King/Queen → Find the most active commenter
🏷 Hashtag Hunt → Find photos with specific tags (e.g., #TravelGoals)
🔄 Mutual Friends → Determine mutual followers between users
🛠 Tools Used
Database: MySQL / PostgreSQL
Query Language: SQL
Scripting: Python (optional) for automation
Visualization: Matplotlib, Seaborn
🎯 How to Run the Project
Set up the database:

Import the provided schema (instagram_schema.sql).
Populate the tables using the sample dataset or your own data.
Perform queries:

Use the provided SQL queries to analyze data.
Modify queries to explore more insights.
Visualize results:

Export query results.
Create charts or tables using Python visualization libraries.
🌟 Example Queries
Top 5 Most Followed Users:

SELECT user_id, COUNT(follower_id) AS follower_count
FROM Follows
GROUP BY user_id
ORDER BY follower_count DESC
LIMIT 5;
Most Popular Photo:

SELECT photo_id, COUNT(user_id) AS like_count
FROM Likes
GROUP BY photo_id
ORDER BY like_count DESC
LIMIT 1;
Photos Tagged with #Travel:

SELECT Photos.photo_id, Photos.caption
FROM Photo_Tags
JOIN Tags ON Photo_Tags.tag_id = Tags.tag_id
JOIN Photos ON Photo_Tags.photo_id = Photos.photo_id
WHERE Tags.tag_name = '#Travel';
💡 Fun Ideas
Create a leaderboard for users based on likes and comments.
Simulate new users joining and interacting.
Add more features like Stories or Highlights.
📚 Learning Outcomes
By working on this project, you’ll gain experience with:

Designing and implementing relational databases
Writing SQL queries for analysis
Simulating social media database structures
Analyzing and visualizing data for insights
🥳 Closing Thoughts
This project is not just about SQL—it’s about exploring how popular platforms like Instagram work under the hood. So, dive in, have fun, and flex those data management skills! 💪

Feel free to share feedback or suggestions for improvements. Let’s make this Insta database even cooler! 🚀

Made WITH ❤ by Abhijeet Sahoo

Pull Requests Allowed ✅# Instagram-Clone-SQL[instagram clone database.sql](https://github.com/user-attachments/files/22058613/instagram.clone.database.sql)
[instagram clone database - challenges.sql](https://github.com/user-attachments/files/22058615/instagram.clone.database.-.challenges.sql)
