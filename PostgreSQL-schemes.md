**For getChannelList:**
  CREATE TABLE channels
  ( 
    channel_id SERIAL PRIMARY KEY,
    channel_name VARCHAR (255) UNIQUE NOT NULL
  );

**For getMessageHistory:**
  CREATE TABLE messages
  (
    user_id SERIAL PRIMARY KEY,
    message TEXT 
  );