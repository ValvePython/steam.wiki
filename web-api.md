# Steam Web API

This page might not include all available interfaces as it depends on the key.
See https://lab.xpaw.me/steam_api_documentation.html for a more exhaustive list.

Last updated on: 2015-07-16

ICSGOServers_730
----------------
#### GET GetGameServersStatus (v0001)

IDOTA2Fantasy_205790
--------------------
#### GET GetFantasyPlayerStats (v0001)

    Parameters:
      EndTime                   uint32   optional
        - An optional filter for maximum timestamp
      FantasyLeagueID           uint32   required
        - The fantasy league ID
      PlayerAccountID           uint32   optional
        - An optional filter for a specific player
      SeriesID                  uint32   optional
        - An optional filter for a specific series
      StartTime                 uint32   optional
        - An optional filter for minimum timestamp
      matchid                   uint64   optional
        - An optional filter for a specific match

#### GET GetPlayerOfficialInfo (v0001)

    Parameters:
      accountid                 uint32   required
        - The account ID to look up

IDOTA2Fantasy_570
-----------------
#### GET GetFantasyPlayerStats (v0001)

    Parameters:
      EndTime                   uint32   optional
        - An optional filter for maximum timestamp
      FantasyLeagueID           uint32   required
        - The fantasy league ID
      PlayerAccountID           uint32   optional
        - An optional filter for a specific player
      SeriesID                  uint32   optional
        - An optional filter for a specific series
      StartTime                 uint32   optional
        - An optional filter for minimum timestamp
      matchid                   uint64   optional
        - An optional filter for a specific match

#### GET GetPlayerOfficialInfo (v0001)

    Parameters:
      accountid                 uint32   required
        - The account ID to look up

IDOTA2MatchStats_570
--------------------
#### GET GetRealtimeStats (v0001)

    Parameters:
      server_steam_id           uint64   required

IDOTA2Match_205790
------------------
#### GET GetLeagueListing (v0001)

#### GET GetLiveLeagueGames (v0001)

    Parameters:
      league_id                 uint32   optional
        - Only show matches of the specified league id
      match_id                  uint64   optional
        - Only show matches of the specified match id

#### GET GetMatchDetails (v0001)

    Parameters:
      match_id                  uint64   required
        - Match id

#### GET GetMatchHistory (v0001)

    Parameters:
      account_id                string   optional
        - An account ID to get matches from. This will fail if the user has their match history hidden
      game_mode                 uint32   optional
        - Which game mode to return matches for
      hero_id                   uint32   optional
        - The ID of the hero that must be in the matches being queried
      league_id                 string   optional
        - The league ID to return games from
      matches_requested         string   optional
        - The number of requested matches to return
      min_players               string   optional
        - Minimum number of human players that must be in a match for it to be returned
      skill                     uint32   optional
        - The average skill range of the match, these can be [1-3] with lower numbers being lower skill. Ignored if an account ID is specified
      start_at_match_id         uint64   optional
        - The minimum match ID to start from
      tournament_games_only     string   optional
        - Whether or not tournament games should only be returned

#### GET GetMatchHistoryBySequenceNum (v0001)

    Parameters:
      matches_requested         uint32   optional
      start_at_match_seq_num    uint64   optional

#### GET GetScheduledLeagueGames (v0001)

    Parameters:
      date_max                  uint32   optional
        - The ending time stamp. If this is more than 7 days past the starting time stamp, it will be clamped to 7 days.
      date_min                  uint32   optional
        - The starting time stamp to collect scheduled games from. If ignored, it will use the current time

#### GET GetTeamInfoByTeamID (v0001)

    Parameters:
      start_at_team_id          uint64   optional
      teams_requested           uint32   optional

#### GET GetTournamentPlayerStats (v0001)

    Parameters:
      account_id                string   required
      hero_id                   string   optional
      league_id                 string   optional
      match_id                  uint64   optional
      time_frame                string   optional

IDOTA2Match_570
---------------
#### GET GetLeagueListing (v0001)

#### GET GetLiveLeagueGames (v0001)

    Parameters:
      league_id                 uint32   optional
        - Only show matches of the specified league id
      match_id                  uint64   optional
        - Only show matches of the specified match id

#### GET GetMatchDetails (v0001)

    Parameters:
      match_id                  uint64   required
        - Match id

#### GET GetMatchHistory (v0001)

    Parameters:
      account_id                string   optional
        - An account ID to get matches from. This will fail if the user has their match history hidden
      game_mode                 uint32   optional
        - Which game mode to return matches for
      hero_id                   uint32   optional
        - The ID of the hero that must be in the matches being queried
      league_id                 string   optional
        - The league ID to return games from
      matches_requested         string   optional
        - The number of requested matches to return
      min_players               string   optional
        - Minimum number of human players that must be in a match for it to be returned
      skill                     uint32   optional
        - The average skill range of the match, these can be [1-3] with lower numbers being lower skill. Ignored if an account ID is specified
      start_at_match_id         uint64   optional
        - The minimum match ID to start from
      tournament_games_only     string   optional
        - Whether or not tournament games should only be returned

#### GET GetMatchHistoryBySequenceNum (v0001)

    Parameters:
      matches_requested         uint32   optional
      start_at_match_seq_num    uint64   optional

#### GET GetScheduledLeagueGames (v0001)

    Parameters:
      date_max                  uint32   optional
        - The ending time stamp. If this is more than 7 days past the starting time stamp, it will be clamped to 7 days.
      date_min                  uint32   optional
        - The starting time stamp to collect scheduled games from. If ignored, it will use the current time

#### GET GetTeamInfoByTeamID (v0001)

    Parameters:
      start_at_team_id          uint64   optional
      teams_requested           uint32   optional

#### GET GetTournamentPlayerStats (v0001)

    Parameters:
      account_id                string   required
      hero_id                   string   optional
      league_id                 string   optional
      match_id                  uint64   optional
      time_frame                string   optional

IDOTA2Ticket_570
----------------
#### POST SetSteamAccountPurchased (v0001)

    Parameters:
      eventid                   uint32   required
        - Event ID
      steamid                   uint64   required
        - The 64-bit Steam ID

#### GET SteamAccountValidForEvent (v0001)

    Parameters:
      eventid                   uint32   required
        - Event ID
      steamid                   uint64   required
        - The 64-bit Steam ID

IEconDOTA2_205790
-----------------
#### GET GetEventStatsForAccount (v0001)

    Parameters:
      accountid                 uint32   required
        - The account ID to look up.
      eventid                   uint32   required
        - The League ID of the compendium you're looking for.
      language                  string   optional
        - The language to provide hero names in.

#### GET GetGameItems (v0001)

    Parameters:
      language                  string   optional
        - The language to provide item names in.

#### GET GetHeroes (v0001)

    Parameters:
      itemizedonly              bool     optional
        - Return a list of itemized heroes only.
      language                  string   optional
        - The language to provide hero names in.

#### GET GetItemIconPath (v0001)

    Parameters:
      iconname                  string   required
        - The item icon name to get the CDN path of

#### GET GetRarities (v0001)

    Parameters:
      language                  string   optional
        - The language to provide rarity names in.

#### GET GetTournamentPrizePool (v0001)

    Parameters:
      leagueid                  uint32   optional
        - The ID of the league to get the prize pool of

IEconDOTA2_570
--------------
#### GET GetEventStatsForAccount (v0001)

    Parameters:
      accountid                 uint32   required
        - The account ID to look up.
      eventid                   uint32   required
        - The League ID of the compendium you're looking for.
      language                  string   optional
        - The language to provide hero names in.

#### GET GetGameItems (v0001)

    Parameters:
      language                  string   optional
        - The language to provide item names in.

#### GET GetHeroes (v0001)

    Parameters:
      itemizedonly              bool     optional
        - Return a list of itemized heroes only.
      language                  string   optional
        - The language to provide hero names in.

#### GET GetItemIconPath (v0001)

    Parameters:
      iconname                  string   required
        - The item icon name to get the CDN path of

#### GET GetRarities (v0001)

    Parameters:
      language                  string   optional
        - The language to provide rarity names in.

#### GET GetTournamentPrizePool (v0001)

    Parameters:
      leagueid                  uint32   optional
        - The ID of the league to get the prize pool of

IEconItems_205790
-----------------
#### GET GetPlayerItems (v0001)

    Parameters:
      steamid                   uint64   required
        - The Steam ID to fetch items for

#### GET GetSchema (v0001)

    Parameters:
      language                  string   optional
        - The language to return the names in. Defaults to returning string keys.

#### GET GetSchemaURL (v0001)

#### GET GetStoreMetaData (v0001)

    Parameters:
      language                  string   optional
        - The language to results in.

IEconItems_218620
-----------------
#### GET GetPlayerItems (v0001)

    Parameters:
      steamid                   uint64   required
        - The Steam ID to fetch items for

IEconItems_221540
-----------------
#### GET GetPlayerItems (v0001)

    Parameters:
      steamid                   uint64   required
        - The Steam ID to fetch items for

IEconItems_238460
-----------------
#### GET GetPlayerItems (v0001)

    Parameters:
      steamid                   uint64   required
        - The Steam ID to fetch items for

IEconItems_440
--------------
#### GET GetPlayerItems (v0001)

    Parameters:
      steamid                   uint64   required
        - The Steam ID to fetch items for

#### GET GetSchema (v0001)

    Parameters:
      language                  string   optional
        - The language to return the names in. Defaults to returning string keys.

#### GET GetSchemaURL (v0001)

#### GET GetStoreMetaData (v0001)

    Parameters:
      language                  string   optional
        - The language to results in.

#### GET GetStoreStatus (v0001)

IEconItems_570
--------------
#### GET GetPlayerItems (v0001)

    Parameters:
      steamid                   uint64   required
        - The Steam ID to fetch items for

#### GET GetSchema (v0001)

    Parameters:
      language                  string   optional
        - The language to return the names in. Defaults to returning string keys.

#### GET GetSchemaURL (v0001)

#### GET GetStoreMetaData (v0001)

    Parameters:
      language                  string   optional
        - The language to results in.

IEconItems_620
--------------
#### GET GetPlayerItems (v0001)

    Parameters:
      steamid                   uint64   required
        - The Steam ID to fetch items for

#### GET GetSchema (v0001)

    Parameters:
      language                  string   optional
        - The language to return the names in. Defaults to returning string keys.

IEconItems_730
--------------
#### GET GetPlayerItems (v0001)

    Parameters:
      steamid                   uint64   required
        - The Steam ID to fetch items for

#### GET GetSchema (v0002)

    Parameters:
      language                  string   optional
        - The language to return the names in. Defaults to returning string keys.

#### GET GetSchemaURL (v0002)

#### GET GetStoreMetaData (v0001)

    Parameters:
      language                  string   optional
        - The language to results in.

IEconItems_841
--------------
#### GET GetPlayerItems (v0001)

    Parameters:
      steamid                   uint64   required
        - The Steam ID to fetch items for

#### GET GetSchema (v0001)

    Parameters:
      language                  string   optional
        - The language to return the names in. Defaults to returning string keys.

IGCVersion_205790
-----------------
#### GET GetClientVersion (v0001)

#### GET GetServerVersion (v0001)

IGCVersion_440
--------------
#### GET GetClientVersion (v0001)

#### GET GetServerVersion (v0001)

IGCVersion_570
--------------
#### GET GetClientVersion (v0001)

#### GET GetServerVersion (v0001)

IGCVersion_730
--------------
#### GET GetServerVersion (v0001)

IPortal2Leaderboards_620
------------------------
#### GET GetBucketizedData (v0001)

    Parameters:
      leaderboardName           string   required
        - The leaderboard name to fetch data for.

IPortal2Leaderboards_841
------------------------
#### GET GetBucketizedData (v0001)

    Parameters:
      leaderboardName           string   required
        - The leaderboard name to fetch data for.

ISteamApps
----------
#### GET GetAppList (v0001)

#### GET GetAppList (v0002)

#### GET GetServersAtAddress (v0001)

    Parameters:
      addr                      string   required
        - IP or IP:queryport to list

#### GET UpToDateCheck (v0001)

    Parameters:
      appid                     uint32   required
        - AppID of game
      version                   uint32   required
        - The installed version of the game

ISteamCDN
---------
#### POST SetClientFilters (v0001)

    Parameters:
      allowedasns               string   optional
        - comma-separated list of allowed client network AS numbers - blank for not used
      allowedipblocks           string   optional
        - comma-separated list of allowed IP address blocks in CIDR format - blank for not used
      allowedipcountries        string   optional
        - comma-separated list of allowed client IP country codes in ISO 3166-1 format - blank for not used
      cdnname                   string   required
        - Steam name of CDN property
      key                       string   required
        - access key

ISteamDirectory
---------------
#### GET GetCMList (v0001)

    Parameters:
      cellid                    uint32   required
        - Client's Steam cell ID
      maxcount                  uint32   optional
        - Max number of servers to return

ISteamEconomy
-------------
#### GET GetAssetClassInfo (v0001)

    Parameters:
      appid                     uint32   required
        - Must be a steam economy app.
      class_count               uint32   required
        - Number of classes requested. Must be at least one.
      classid                   uint64   required
        - Class ID of the nth class.
      instanceid                uint64   optional
        - Instance ID of the nth class.
      language                  string   optional
        - The user's local language

#### GET GetAssetPrices (v0001)

    Parameters:
      appid                     uint32   required
        - Must be a steam economy app.
      currency                  string   optional
        - The currency to filter for
      language                  string   optional
        - The user's local language

ISteamEnvoy
-----------
#### POST PaymentOutNotification (v0001)

#### POST PaymentOutReversalNotification (v0001)

ISteamNews
----------
#### GET GetNewsForApp (v0001)

    Parameters:
      appid                     uint32   required
        - AppID to retrieve news for
      count                     uint32   optional
        - # of posts to retrieve (default 20)
      enddate                   uint32   optional
        - Retrieve posts earlier than this date (unix epoch timestamp)
      maxlength                 uint32   optional
        - Maximum length for the content to return, if this is 0 the full content is returned, if it's less then a blurb is generated to fit.

#### GET GetNewsForApp (v0002)

    Parameters:
      appid                     uint32   required
        - AppID to retrieve news for
      count                     uint32   optional
        - # of posts to retrieve (default 20)
      enddate                   uint32   optional
        - Retrieve posts earlier than this date (unix epoch timestamp)
      feeds                     string   optional
        - Comma-seperated list of feed names to return news for
      maxlength                 uint32   optional
        - Maximum length for the content to return, if this is 0 the full content is returned, if it's less then a blurb is generated to fit.

ISteamPayPalPaymentsHub
-----------------------
#### POST PayPalPaymentsHubPaymentNotification (v0001)

ISteamRemoteStorage
-------------------
#### POST GetCollectionDetails (v0001)

    Parameters:
      collectioncount           uint32   required
        - Number of collections being requested
      publishedfileids          uint64[] required
        - collection ids to get the details for

#### POST GetPublishedFileDetails (v0001)

    Parameters:
      itemcount                 uint32   required
        - Number of items being requested
      publishedfileids          uint64[] required
        - published file id to look up

#### GET GetUGCFileDetails (v0001)

    Parameters:
      appid                     uint32   required
        - appID of product
      steamid                   uint64   optional
        - If specified, only returns details if the file is owned by the SteamID specified
      ugcid                     uint64   required
        - ID of UGC file to get info for

ISteamUser
----------
#### GET GetFriendList (v0001)

    Parameters:
      key                       string   required
        - access key
      relationship              string   optional
        - relationship type (ex: friend)
      steamid                   uint64   required
        - SteamID of user

#### GET GetPlayerBans (v0001)

    Parameters:
      key                       string   required
        - access key
      steamids                  string   required
        - Comma-delimited list of SteamIDs

#### GET GetPlayerSummaries (v0001)

    Parameters:
      key                       string   required
        - access key
      steamids                  string   required
        - Comma-delimited list of SteamIDs

#### GET GetPlayerSummaries (v0002)

    Parameters:
      key                       string   required
        - access key
      steamids                  string   required
        - Comma-delimited list of SteamIDs (max: 100)

#### GET GetUserGroupList (v0001)

    Parameters:
      key                       string   required
        - access key
      steamid                   uint64   required
        - SteamID of user

#### GET ResolveVanityURL (v0001)

    Parameters:
      key                       string   required
        - access key
      url_type                  int32    optional
        - The type of vanity URL. 1 (default): Individual profile, 2: Group, 3: Official game group
      vanityurl                 string   required
        - The vanity URL to get a SteamID for

ISteamUserAuth
--------------
#### POST AuthenticateUser (v0001)

    Parameters:
      encrypted_loginkey        rawbinary required
        - Should be the users hashed loginkey, AES encrypted with the sessionkey.
      sessionkey                rawbinary required
        - Should be a 32 byte random blob of data, which is then encrypted with RSA using the Steam system's public key.  Randomness is important here for security.
      steamid                   uint64   required
        - Should be the users steamid, unencrypted.

#### GET AuthenticateUserTicket (v0001)

    Parameters:
      appid                     uint32   required
        - appid of game
      key                       string   required
        - access key
      ticket                    string   required
        - Ticket from GetAuthSessionTicket.

ISteamUserOAuth
---------------
#### GET GetTokenDetails (v0001)

    Parameters:
      access_token              string   required
        - OAuth2 token for which to return details

ISteamUserStats
---------------
#### GET GetGlobalAchievementPercentagesForApp (v0001)

    Parameters:
      gameid                    uint64   required
        - GameID to retrieve the achievement percentages for

#### GET GetGlobalAchievementPercentagesForApp (v0002)

    Parameters:
      gameid                    uint64   required
        - GameID to retrieve the achievement percentages for

#### GET GetGlobalStatsForGame (v0001)

    Parameters:
      appid                     uint32   required
        - AppID that we're getting global stats for
      count                     uint32   required
        - Number of stats get data for
      enddate                   uint32   optional
        - End date for daily totals (unix epoch timestamp)
      name                      string[] required
        - Names of stat to get data for
      startdate                 uint32   optional
        - Start date for daily totals (unix epoch timestamp)

#### GET GetNumberOfCurrentPlayers (v0001)

    Parameters:
      appid                     uint32   required
        - AppID that we're getting user count for

#### GET GetPlayerAchievements (v0001)

    Parameters:
      appid                     uint32   required
        - AppID to get achievements for
      key                       string   required
        - access key
      l                         string   optional
        - Language to return strings for
      steamid                   uint64   required
        - SteamID of user

#### GET GetSchemaForGame (v0001)

    Parameters:
      appid                     uint32   required
        - appid of game
      key                       string   required
        - access key
      l                         string   optional
        - localized langauge to return (english, french, etc.)

#### GET GetSchemaForGame (v0002)

    Parameters:
      appid                     uint32   required
        - appid of game
      key                       string   required
        - access key
      l                         string   optional
        - localized language to return (english, french, etc.)

#### GET GetUserStatsForGame (v0001)

    Parameters:
      appid                     uint32   required
        - appid of game
      key                       string   required
        - access key
      steamid                   uint64   required
        - SteamID of user

#### GET GetUserStatsForGame (v0002)

    Parameters:
      appid                     uint32   required
        - appid of game
      key                       string   required
        - access key
      steamid                   uint64   required
        - SteamID of user

ISteamWebAPIUtil
----------------
#### GET GetServerInfo (v0001)

#### GET GetSupportedAPIList (v0001)

    Parameters:
      key                       string   optional
        - access key

ISteamWebUserPresenceOAuth
--------------------------
#### POST PollStatus (v0001)

    Parameters:
      message                   uint32   required
        - Message that was last known to the user
      pollid                    uint32   optional
        - Caller-specific poll id
      secidletime               uint32   optional
        - How many seconds is client considering itself idle, e.g. screen is off
      sectimeout                uint32   optional
        - Long-poll timeout in seconds
      steamid                   string   required
        - Steam ID of the user
      umqid                     uint64   required
        - UMQ Session ID
      use_accountids            uint32   optional
        - Boolean, 0 (default): return steamid_from in output, 1: return accountid_from

ITFItems_440
------------
#### GET GetGoldenWrenches (v0002)

ITFPromos_205790
----------------
#### GET GetItemID (v0001)

    Parameters:
      promoid                   uint32   required
        - The promo ID to grant an item for
      steamid                   uint64   required
        - The Steam ID to fetch items for

#### POST GrantItem (v0001)

    Parameters:
      promoid                   uint32   required
        - The promo ID to grant an item for
      steamid                   uint64   required
        - The Steam ID to fetch items for

ITFPromos_440
-------------
#### GET GetItemID (v0001)

    Parameters:
      promoid                   uint32   required
        - The promo ID to grant an item for
      steamid                   uint64   required
        - The Steam ID to fetch items for

#### POST GrantItem (v0001)

    Parameters:
      promoid                   uint32   required
        - The promo ID to grant an item for
      steamid                   uint64   required
        - The Steam ID to fetch items for

ITFPromos_570
-------------
#### GET GetItemID (v0001)

    Parameters:
      promoid                   uint32   required
        - The promo ID to grant an item for
      steamid                   uint64   required
        - The Steam ID to fetch items for

#### POST GrantItem (v0001)

    Parameters:
      promoid                   uint32   required
        - The promo ID to grant an item for
      steamid                   uint64   required
        - The Steam ID to fetch items for

ITFPromos_620
-------------
#### GET GetItemID (v0001)

    Parameters:
      PromoID                   uint32   required
        - The promo ID to grant an item for
      steamid                   uint64   required
        - The Steam ID to fetch items for

#### POST GrantItem (v0001)

    Parameters:
      PromoID                   uint32   required
        - The promo ID to grant an item for
      steamid                   uint64   required
        - The Steam ID to fetch items for

ITFPromos_730
-------------
#### GET GetItemID (v0001)

    Parameters:
      PromoID                   uint32   required
        - The promo ID to grant an item for
      steamid                   uint64   required
        - The Steam ID to fetch items for

#### POST GrantItem (v0001)

    Parameters:
      PromoID                   uint32   required
        - The promo ID to grant an item for
      steamid                   uint64   required
        - The Steam ID to fetch items for

ITFPromos_841
-------------
#### GET GetItemID (v0001)

    Parameters:
      PromoID                   uint32   required
        - The promo ID to grant an item for
      steamid                   uint64   required
        - The Steam ID to fetch items for

#### POST GrantItem (v0001)

    Parameters:
      PromoID                   uint32   required
        - The promo ID to grant an item for
      steamid                   uint64   required
        - The Steam ID to fetch items for

IGameServersService
-------------------
#### GET GetAccountList (v0001)

    Gets a list of game server accounts with their logon tokens

    Parameters:
      key                       string   required
        - Access key

#### POST CreateAccount (v0001)

    Creates a persistent game server account

    Parameters:
      appid                     uint32   required
        - The app to use the account for
      key                       string   required
        - Access key
      memo                      string   required
        - The memo to set on the new account

#### POST SetMemo (v0001)

    This method changes the memo associated with the game server account. Memos do not affect the account in any way. The memo shows up in the GetAccountList response and serves only as a reminder of what the account is used for.

    Parameters:
      key                       string   required
        - Access key
      memo                      string   required
        - The memo to set on the new account
      steamid                   uint64   required
        - The SteamID of the game server to set the memo on

#### POST ResetLoginToken (v0001)

    Generates a new login token for the specified game server

    Parameters:
      key                       string   required
        - Access key
      steamid                   uint64   required
        - The SteamID of the game server to reset the login token of

#### GET GetAccountPublicInfo (v0001)

    Gets public information about a given game server account

    Parameters:
      key                       string   required
        - Access key
      steamid                   uint64   required
        - The SteamID of the game server to get info on

#### GET GetServerSteamIDsByIP (v0001)

    Gets a list of server SteamIDs given a list of IPs

    Parameters:
      key                       string   required
        - Access key
      server_ips                string   required

#### GET GetServerIPsBySteamID (v0001)

    Gets a list of server IP addresses given a list of SteamIDs

    Parameters:
      key                       string   required
        - Access key
      server_steamids           uint64   required

IPublishedFileService
---------------------
#### GET QueryFiles (v0001)

    Performs a search query for published files

    Parameters:
      appid                     uint32   required
        - App that consumes the files
      cache_max_age_seconds     uint32   optional
        - Allow stale data to be returned for the specified number of seconds.
      child_publishedfileid     uint64   required
        - Find all items that reference the given item.
      creator_appid             uint32   required
        - App that created the files
      days                      uint32   required
        - If query_type is k_PublishedFileQueryType_RankedByTrend, then this is the number of days to get votes for [1,7].
      excludedtags              string   required
        - (Optional) Tags that must NOT be present on a published file to satisfy the query.
      filetype                  uint32   required
        - EPublishedFileInfoMatchingFileType
      include_recent_votes_only bool     required
        - If query_type is k_PublishedFileQueryType_RankedByTrend, then limit result set just to items that have votes within the day range given
      key                       string   required
        - Access key
      language                  int32    optional
        - Language to search in and also what gets returned. Defaults to English.
      match_all_tags            bool     optional
        - If true, then items must have all the tags specified, otherwise they must have at least one of the tags.
      numperpage                uint32   optional
        - (Optional) The number of results, per page to return.
      omitted_flags             string   required
        - Flags that must not be set on any returned items
      page                      uint32   required
        - Current page
      query_type                uint32   required
        - enumeration EPublishedFileQueryType in clientenums.h
      required_flags            string   required
        - Required flags that must be set on any returned items
      required_kv_tags          {message} required
        - Required key-value tags to match on.
      requiredtags              string   required
        - Tags to match on. See match_all_tags parameter below
      return_children           bool     required
        - Return child item ids in the file details
      return_for_sale_data      bool     required
        - Return pricing information, if applicable
      return_kv_tags            bool     required
        - Return key-value tags in the file details
      return_metadata           bool     optional
        - Populate the metadata
      return_previews           bool     required
        - Return preview image and video details in the file details
      return_short_description  bool     required
        - Populate the short_description field instead of file_description
      return_tags               bool     required
        - Return tags in the file details
      return_vote_data          bool     required
        - Return vote data
      search_text               string   required
        - Text to match in the item's title or description
      totalonly                 bool     required
        - (Optional) If true, only return the total number of files that satisfy this query.

IPlayerService
--------------
#### POST RecordOfflinePlaytime (v0001)

    Tracks playtime for a user when they are offline

    Parameters:
      play_sessions             {message} required
      steamid                   uint64   required
      ticket                    string   required

#### GET GetRecentlyPlayedGames (v0001)

    Gets information about a player's recently played games

    Parameters:
      count                     uint32   required
        - The number of games to return (0/unset: all)
      key                       string   required
        - Access key
      steamid                   uint64   required
        - The player we're asking about

#### GET GetOwnedGames (v0001)

    Return a list of games owned by the player

    Parameters:
      appids_filter             uint32   required
        - if set, restricts result set to the passed in apps
      include_appinfo           bool     required
        - true if we want additional details (name, icon) about each game
      include_played_free_games bool     required
        - Free games are excluded by default.  If this is set, free games the user has played will be returned.
      key                       string   required
        - Access key
      steamid                   uint64   required
        - The player we're asking about

#### GET GetSteamLevel (v0001)

    Returns the Steam Level of a user

    Parameters:
      key                       string   required
        - Access key
      steamid                   uint64   required
        - The player we're asking about

#### GET GetBadges (v0001)

    Gets badges that are owned by a specific user

    Parameters:
      key                       string   required
        - Access key
      steamid                   uint64   required
        - The player we're asking about

#### GET GetCommunityBadgeProgress (v0001)

    Gets all the quests needed to get the specified badge, and which are completed

    Parameters:
      badgeid                   int32    required
        - The badge we're asking about
      key                       string   required
        - Access key
      steamid                   uint64   required
        - The player we're asking about

#### GET IsPlayingSharedGame (v0001)

    Returns valid lender SteamID if game currently played is borrowed

    Parameters:
      appid_playing             uint32   required
        - The game player is currently playing
      key                       string   required
        - Access key
      steamid                   uint64   required
        - The player we're asking about

IEconService
------------
#### GET GetTradeOffers (v0001)

    Get a list of sent or received trade offers

    Parameters:
      active_only               bool     required
        - Indicates we should only return offers which are still active, or offers that have changed in state since the time_historical_cutoff
      get_descriptions          bool     required
        - If set, the item display data for the items included in the returned trade offers will also be returned.
      get_received_offers       bool     required
        - Request the list of received offers.
      get_sent_offers           bool     required
        - Request the list of sent offers.
      historical_only           bool     required
        - Indicates we should only return offers which are not active.
      key                       string   required
        - Access key
      language                  string   required
        - The language to use when loading item display data.
      time_historical_cutoff    uint32   required
        - When active_only is set, offers updated since this time will also be returned

#### GET GetTradeOffer (v0001)

    Gets a specific trade offer

    Parameters:
      key                       string   required
        - Access key
      language                  string   required
      tradeofferid              uint64   required

#### GET GetTradeOffersSummary (v0001)

    Get counts of pending and new trade offers

    Parameters:
      key                       string   required
        - Access key
      time_last_visit           uint32   required
        - The time the user last visited.  If not passed, will use the time the user last visited the trade offer page.

#### POST DeclineTradeOffer (v0001)

    Decline a trade offer someone sent to us

    Parameters:
      key                       string   required
        - Access key
      tradeofferid              uint64   required

#### POST CancelTradeOffer (v0001)

    Cancel a trade offer we sent

    Parameters:
      key                       string   required
        - Access key
      tradeofferid              uint64   required

ICheatReportingService
----------------------
#### POST ReportCheatData (v0001)

    Reports cheat data. Only use on test account that is running the game but not in a multiplayer session.

    Parameters:
      appid                     uint32   required
        - The appid.
      cheat_process_id          uint32   required
        - process ID of the cheat process that ran
      cheatname                 string   required
        - descriptive name for the cheat.
      game_process_id           uint32   required
        - process ID of the running game.
      key                       string   required
        - Access key
      pathandfilename           string   required
        - path and file name of the cheat executable.
      steamid                   uint64   required
        - steamid of the user running and reporting the cheat.
      time_now                  uint64   required
        - local system time now.
      time_started              uint64   required
        - local system time when cheat process started. ( 0 if not yet run )
      time_stopped              uint64   required
        - local system time when cheat process stopped. ( 0 if still running )
      webcheaturl               string   required
        - web url where the cheat was found and downloaded.

IAccountRecoveryService
-----------------------
#### POST ReportAccountRecoveryData (v0001)

    Send account recovery data

    Parameters:
      install_config            string   required
      loginuser_list            string   required
      machineid                 string   required
      shasentryfile             string   required

#### POST RetrieveAccountRecoveryData (v0001)

    Send account recovery data

    Parameters:
      requesthandle             string   required
