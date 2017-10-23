# Users
*  int id not null
*  string name not null
*  string avatar_url not null
*  string email not null
*  string session_token not null
*  string password_digest not null
*  string blurb not null

# Article
*  int id not null
*  int user_id not null
*  string title not null
*  text body not null
*  string blurb not null

# Response
*  int id not null
*  int user_id not null
*  int article_id not null
*  int parent_response_id,
*  text body not null

# Clap
*  int id not null
*  int user_id not null
*  int content_id  not null
*  string clappable_type (polymorphic assoc, stories and responses can be clapped)
*  int times_clapped not null (number of times user clapped for this content, seems preferable to storing each one individually)

# Follow
*  int id not null
*  int follower_id not null
*  int followed_id not null
*  string followable_type (polymorphic assoc, users and topics can be followed)

# Topic
*  int id not null
*  string name not null

# TopicTag
*  int id not null
*  int topic_id not null
*  int article_id not null
