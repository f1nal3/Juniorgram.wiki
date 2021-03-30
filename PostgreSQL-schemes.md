**For getChannelList:**
  CREATE TABLE channels
  ( 
    channel_id serial PRIMARY KEY,
    channel_name VARCHAR (255) UNIQUE NOT NULL
  );

**For getMessageHistory:**
  create table messages
  (
    user_id integer,
    message text
  );