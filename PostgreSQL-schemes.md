CREATE TABLE "Users" (
  "ID" serial PRIMARY KEY
);

CREATE TABLE "UserAccountData" (
  "UserID"       int          NOT NULL,
  "Email"        varchar(32)  UNIQUE NOT NULL,
  "Login"        varchar(128) UNIQUE NOT NULL,
  "PasswordHash" varchar(128) UNIQUE NOT NULL
);

CREATE TABLE "UserPersonalData" (
  "UserID"       int          NOT NULL,
  "FirstName"    varchar(32),
  "SecondName"   varchar(32),
  "Birthday"     date,
  "Sex"          boolean
);

CREATE TABLE "UserFriendsData" (
  "UserID"       int          NOT NULL,
  "FriendID"     int          UNIQUE NOT NULL
);

CREATE TABLE "UserOwnsMsgs" (
  "FromID"       int          NOT NULL,
  "ToId"         int          NOT NULL,
  "SendTime"     timestamp    NOT NULL,
  "Msg"          text         NOT NULL
);

CREATE TABLE "UserChannlesData" (
  "UserID"       int          NOT NULL,
  "ChannelID"    int          NOT NULL
);
-- ==================================================================
CREATE TABLE "Channels" (
  "ID"           serial       PRIMARY KEY,
  "CreatorID"    int          UNIQUE NOT NULL,
  "PinnedMsg"    text
);
-- ==================================================================
CREATE TABLE "ChannelUsers" (
  "ChannelID"    int          NOT NULL,
  "UserID"       int          NOT NULL
);

CREATE TABLE "ChannelMsgs" (
  "ChannelID"    int          NOT NULL,
  "SenderID"     int          NOT NULL,
  "SendTime"     timestamp    NOT NULL,
  "Msg"          text         NOT NULL
);
-- ==================================================================
CREATE TABLE "ChannelImages" (
  "ChannelID"    int          NOT NULL,
  "ImageID"      int          NOT NULL,
  "SaveDate"     timestamp    NOT NULL,
  "SenderID"     int          NOT NULL
);

CREATE TABLE "ChannelFiles" (
  "ChannelID"    int 		  NOT NULL,
  "FileID"       int 		  NOT NULL,
  "SaveDate"     timestamp    NOT NULL,
  "SenderID"     int 		  NOT NULL
);

CREATE TABLE "ChannelVideos" (
  "ChannelID"    int          NOT NULL,
  "VideoID"      int          NOT NULL,
  "SaveDate"     timestamp    NOT NULL,
  "SenderID"     int          NOT NULL
);

CREATE TABLE "ChannelAudio" (
  "ChannelID"    int 		  NOT NULL,
  "AudioID"      int 		  NOT NULL,
  "SaveDate"     timestamp    NOT NULL,
  "SenderID"     int 		  NOT NULL
);

CREATE TABLE "ChannelLinks" (
  "ChannelID"   int 		  NOT NULL,
  "LinkID"      int 		  NOT NULL,
  "SaveDate"    timestamp 	  NOT NULL,
  "SenderID"    int 		  NOT NULL
);
-- ==================================================================
CREATE TABLE "Images" (
  "ImageID"     serial 		  PRIMARY KEY,
  "ImageName"   varchar(32)   NOT NULL,
  "ImageData"   bytea 		  NOT NULL
);

CREATE TABLE "Files" (
  "FileID" 		serial 		  PRIMARY KEY,
  "FileName" 	varchar(32)   NOT NULL,
  "FileData" 	bytea 		  NOT NULL
);

CREATE TABLE "Videos" (
  "VideoID" 	serial 		  PRIMARY KEY,
  "VideoName"   varchar(32)   NOT NULL,
  "VideoData"   bytea 		  NOT NULL
);

CREATE TABLE "Audio" (
  "AudioID"     serial 		  PRIMARY KEY,
  "AudioName"   varchar(32)   NOT NULL,
  "AudioData"   bytea 		  NOT NULL
);

CREATE TABLE "Links" (
  "LinkID" 		serial 		  PRIMARY KEY,
  "Link" 		varchar(64)   NOT NULL
);
-- ==================================================================
-- ==================================================================
ALTER TABLE "UserAccountData" ADD FOREIGN KEY ("UserID")
REFERENCES "Users" ("ID") ON DELETE CASCADE;
-- ==================================================================
ALTER TABLE "UserPersonalData" ADD FOREIGN KEY ("UserID") 
REFERENCES "Users" ("ID") ON DELETE SET NULL;
-- ==================================================================
ALTER TABLE "UserFriendsData" ADD FOREIGN KEY ("UserID")
REFERENCES "Users" ("ID") ON DELETE SET NULL;

ALTER TABLE "UserFriendsData" ADD FOREIGN KEY ("FriendID")
REFERENCES "Users" ("ID") ON DELETE SET NULL;
-- ==================================================================
ALTER TABLE "UserOwnsMsgs" ADD FOREIGN KEY ("FromID")
REFERENCES "Users" ("ID") ON DELETE SET NULL;
-- ==================================================================
ALTER TABLE "UserChannlesData" ADD FOREIGN KEY ("UserID")
REFERENCES "Users" ("ID") ON DELETE SET NULL;

ALTER TABLE "UserChannlesData" ADD FOREIGN KEY ("ChannelID")
REFERENCES "Channels" ("ID") ON DELETE SET NULL;
 -- ==================================================================
ALTER TABLE "Channels" ADD FOREIGN KEY ("CreatorID")
REFERENCES "Users" ("ID") ON DELETE SET NULL;
-- ==================================================================
ALTER TABLE "ChannelUsers" ADD FOREIGN KEY ("ChannelID")
REFERENCES "Channels" ("ID") ON DELETE SET NULL;

ALTER TABLE "ChannelUsers" ADD FOREIGN KEY ("UserID")
REFERENCES "Users" ("ID") ON DELETE SET NULL;
-- ==================================================================
ALTER TABLE "ChannelMsgs" ADD FOREIGN KEY ("ChannelID")
REFERENCES "Channels" ("ID") ON DELETE SET NULL;

ALTER TABLE "ChannelMsgs" ADD FOREIGN KEY ("SenderID")
REFERENCES "Users" ("ID") ON DELETE SET NULL;
-- ==================================================================
ALTER TABLE "ChannelImages" ADD FOREIGN KEY ("ChannelID")
REFERENCES "Channels" ("ID") ON DELETE SET NULL;

ALTER TABLE "ChannelImages" ADD FOREIGN KEY ("SenderID")
REFERENCES "Users" ("ID") ON DELETE SET NULL;

ALTER TABLE "ChannelImages" ADD FOREIGN KEY ("ImageID")
REFERENCES "Images" ("ImageID") ON DELETE SET NULL;
-- ==================================================================
ALTER TABLE "ChannelFiles" ADD FOREIGN KEY ("ChannelID")
REFERENCES "Channels" ("ID") ON DELETE SET NULL;

ALTER TABLE "ChannelFiles" ADD FOREIGN KEY ("SenderID")
REFERENCES "Users" ("ID") ON DELETE SET NULL;

ALTER TABLE "ChannelFiles" ADD FOREIGN KEY ("FileID")
REFERENCES "Files" ("FileID") ON DELETE SET NULL;
-- ==================================================================
ALTER TABLE "ChannelVideos" ADD FOREIGN KEY ("ChannelID")
REFERENCES "Channels" ("ID") ON DELETE SET NULL;

ALTER TABLE "ChannelVideos" ADD FOREIGN KEY ("SenderID")
REFERENCES "Users" ("ID") ON DELETE SET NULL;

ALTER TABLE "ChannelVideos" ADD FOREIGN KEY ("VideoID")
REFERENCES "Videos" ("VideoID") ON DELETE SET NULL;
-- ==================================================================
ALTER TABLE "ChannelAudio" ADD FOREIGN KEY ("ChannelID")
REFERENCES "Channels" ("ID") ON DELETE SET NULL;

ALTER TABLE "ChannelAudio" ADD FOREIGN KEY ("SenderID")
REFERENCES "Users" ("ID") ON DELETE SET NULL;

ALTER TABLE "ChannelAudio" ADD FOREIGN KEY ("AudioID")
REFERENCES "Audio" ("AudioID") ON DELETE SET NULL;
-- ==================================================================
ALTER TABLE "ChannelLinks" ADD FOREIGN KEY ("ChannelID")
REFERENCES "Channels" ("ID") ON DELETE SET NULL;

ALTER TABLE "ChannelLinks" ADD FOREIGN KEY ("SenderID")
REFERENCES "Users" ("ID") ON DELETE SET NULL;

ALTER TABLE "ChannelLinks" ADD FOREIGN KEY ("LinkID")
 REFERENCES "Links" ("LinkID") ON DELETE SET NULL;
-- ==================================================================