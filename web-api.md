Steam Web API - List of all interfaces and methods

## ICSGOServers_730

##### GetGameServersStatus (version: 1)
  
IDOTA2Fantasy_205790
--------------------
  GetFantasyPlayerStats (version: 1)
    
    Parameters::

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
  
  GetPlayerOfficialInfo (version: 1)
    
    Parameters::

      accountid                 uint32   required
        - The account ID to look up
  
IDOTA2Fantasy_570
-----------------
  GetFantasyPlayerStats (version: 1)
    
    Parameters::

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
  
  GetPlayerOfficialInfo (version: 1)
    
    Parameters::

      accountid                 uint32   required
        - The account ID to look up
  
IDOTA2MatchStats_570
--------------------
  GetRealtimeStats (version: 1)
    
    Parameters::

      server_steam_id           uint64   required
  
IDOTA2Match_205790
------------------
  GetLeagueListing (version: 1)
  
  GetLiveLeagueGames (version: 1)
    
    Parameters::

      league_id                 uint32   optional
        - Only show matches of the specified league id
      match_id                  uint64   optional
        - Only show matches of the specified match id
  
  GetMatchDetails (version: 1)
    
    Parameters::

      match_id                  uint64   required
        - Match id
  
  GetMatchHistory (version: 1)
    
    Parameters::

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
  
  GetMatchHistoryBySequenceNum (version: 1)
    
    Parameters::

      matches_requested         uint32   optional
      start_at_match_seq_num    uint64   optional
  
  GetScheduledLeagueGames (version: 1)
    
    Parameters::

      date_max                  uint32   optional
        - The ending time stamp. If this is more than 7 days past the starting time stamp, it will be clamped to 7 days.
      date_min                  uint32   optional
        - The starting time stamp to collect scheduled games from. If ignored, it will use the current time
  
  GetTeamInfoByTeamID (version: 1)
    
    Parameters::

      start_at_team_id          uint64   optional
      teams_requested           uint32   optional
  
  GetTournamentPlayerStats (version: 1)
    
    Parameters::

      account_id                string   required
      hero_id                   string   optional
      league_id                 string   optional
      match_id                  uint64   optional
      time_frame                string   optional
  
IDOTA2Match_570
---------------
  GetLeagueListing (version: 1)
  
  GetLiveLeagueGames (version: 1)
    
    Parameters::

      league_id                 uint32   optional
        - Only show matches of the specified league id
      match_id                  uint64   optional
        - Only show matches of the specified match id
  
  GetMatchDetails (version: 1)
    
    Parameters::

      match_id                  uint64   required
        - Match id
  
  GetMatchHistory (version: 1)
    
    Parameters::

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
  
  GetMatchHistoryBySequenceNum (version: 1)
    
    Parameters::

      matches_requested         uint32   optional
      start_at_match_seq_num    uint64   optional
  
  GetScheduledLeagueGames (version: 1)
    
    Parameters::

      date_max                  uint32   optional
        - The ending time stamp. If this is more than 7 days past the starting time stamp, it will be clamped to 7 days.
      date_min                  uint32   optional
        - The starting time stamp to collect scheduled games from. If ignored, it will use the current time
  
  GetTeamInfoByTeamID (version: 1)
    
    Parameters::

      start_at_team_id          uint64   optional
      teams_requested           uint32   optional
  
  GetTournamentPlayerStats (version: 1)
    
    Parameters::

      account_id                string   required
      hero_id                   string   optional
      league_id                 string   optional
      match_id                  uint64   optional
      time_frame                string   optional
  
IDOTA2Ticket_570
----------------
  SetSteamAccountPurchased (version: 1)
    
    Parameters::

      eventid                   uint32   required
        - Event ID
      steamid                   uint64   required
        - The 64-bit Steam ID
  
  SteamAccountValidForEvent (version: 1)
    
    Parameters::

      eventid                   uint32   required
        - Event ID
      steamid                   uint64   required
        - The 64-bit Steam ID
  
IEconDOTA2_205790
-----------------
  GetEventStatsForAccount (version: 1)
    
    Parameters::

      accountid                 uint32   required
        - The account ID to look up.
      eventid                   uint32   required
        - The League ID of the compendium you're looking for.
      language                  string   optional
        - The language to provide hero names in.
  
  GetGameItems (version: 1)
    
    Parameters::

      language                  string   optional
        - The language to provide item names in.
  
  GetHeroes (version: 1)
    
    Parameters::

      itemizedonly              bool     optional
        - Return a list of itemized heroes only.
      language                  string   optional
        - The language to provide hero names in.
  
  GetItemIconPath (version: 1)
    
    Parameters::

      iconname                  string   required
        - The item icon name to get the CDN path of
  
  GetRarities (version: 1)
    
    Parameters::

      language                  string   optional
        - The language to provide rarity names in.
  
  GetTournamentPrizePool (version: 1)
    
    Parameters::

      leagueid                  uint32   optional
        - The ID of the league to get the prize pool of
  
IEconDOTA2_570
--------------
  GetEmoticonAccessForUser (version: 1)
    
    Parameters::

      steamid                   uint64   required
        - Steam ID of user.
  
  GetEmoticons (version: 1)
  
  GetEventStatsForAccount (version: 1)
    
    Parameters::

      accountid                 uint32   required
        - The account ID to look up.
      eventid                   uint32   required
        - The League ID of the compendium you're looking for.
      language                  string   optional
        - The language to provide hero names in.
  
  GetGameItems (version: 1)
    
    Parameters::

      language                  string   optional
        - The language to provide item names in.
  
  GetHeroes (version: 1)
    
    Parameters::

      itemizedonly              bool     optional
        - Return a list of itemized heroes only.
      language                  string   optional
        - The language to provide hero names in.
  
  GetItemIconPath (version: 1)
    
    Parameters::

      iconname                  string   required
        - The item icon name to get the CDN path of
  
  GetRarities (version: 1)
    
    Parameters::

      language                  string   optional
        - The language to provide rarity names in.
  
  GetTournamentPrizePool (version: 1)
    
    Parameters::

      leagueid                  uint32   optional
        - The ID of the league to get the prize pool of
  
IEconItems_205790
-----------------
  GetPlayerItems (version: 1)
    
    Parameters::

      steamid                   uint64   required
        - The Steam ID to fetch items for
  
  GetSchema (version: 1)
    
    Parameters::

      language                  string   optional
        - The language to return the names in. Defaults to returning string keys.
  
  GetSchemaURL (version: 1)
  
  GetStoreMetaData (version: 1)
    
    Parameters::

      language                  string   optional
        - The language to results in.
  
IEconItems_218620
-----------------
  GetPlayerItems (version: 1)
    
    Parameters::

      steamid                   uint64   required
        - The Steam ID to fetch items for
  
IEconItems_221540
-----------------
  GetPlayerItems (version: 1)
    
    Parameters::

      steamid                   uint64   required
        - The Steam ID to fetch items for
  
IEconItems_238460
-----------------
  GetPlayerItems (version: 1)
    
    Parameters::

      steamid                   uint64   required
        - The Steam ID to fetch items for
  
IEconItems_440
--------------
  GetPlayerItems (version: 1)
    
    Parameters::

      steamid                   uint64   required
        - The Steam ID to fetch items for
  
  GetSchema (version: 1)
    
    Parameters::

      language                  string   optional
        - The language to return the names in. Defaults to returning string keys.
  
  GetSchemaURL (version: 1)
  
  GetStoreMetaData (version: 1)
    
    Parameters::

      language                  string   optional
        - The language to results in.
  
  GetStoreStatus (version: 1)
  
IEconItems_570
--------------
  GetPlayerItems (version: 1)
    
    Parameters::

      steamid                   uint64   required
        - The Steam ID to fetch items for
  
  GetSchema (version: 1)
    
    Parameters::

      language                  string   optional
        - The language to return the names in. Defaults to returning string keys.
  
  GetSchemaURL (version: 1)
  
  GetStoreMetaData (version: 1)
    
    Parameters::

      language                  string   optional
        - The language to results in.
  
IEconItems_620
--------------
  GetPlayerItems (version: 1)
    
    Parameters::

      steamid                   uint64   required
        - The Steam ID to fetch items for
  
  GetSchema (version: 1)
    
    Parameters::

      language                  string   optional
        - The language to return the names in. Defaults to returning string keys.
  
IEconItems_730
--------------
  GetPlayerItems (version: 1)
    
    Parameters::

      steamid                   uint64   required
        - The Steam ID to fetch items for
  
  GetSchema (version: 2)
    
    Parameters::

      language                  string   optional
        - The language to return the names in. Defaults to returning string keys.
  
  GetSchemaURL (version: 2)
  
  GetStoreMetaData (version: 1)
    
    Parameters::

      language                  string   optional
        - The language to results in.
  
IEconItems_841
--------------
  GetPlayerItems (version: 1)
    
    Parameters::

      steamid                   uint64   required
        - The Steam ID to fetch items for
  
  GetSchema (version: 1)
    
    Parameters::

      language                  string   optional
        - The language to return the names in. Defaults to returning string keys.
  
IGCVersion_205790
-----------------
  GetClientVersion (version: 1)
  
  GetServerVersion (version: 1)
  
IGCVersion_440
--------------
  GetClientVersion (version: 1)
  
  GetServerVersion (version: 1)
  
IGCVersion_570
--------------
  GetClientVersion (version: 1)
  
  GetServerVersion (version: 1)
  
IGCVersion_730
--------------
  GetServerVersion (version: 1)
  
IPortal2Leaderboards_620
------------------------
  GetBucketizedData (version: 1)
    
    Parameters::

      leaderboardName           string   required
        - The leaderboard name to fetch data for.
  
IPortal2Leaderboards_841
------------------------
  GetBucketizedData (version: 1)
    
    Parameters::

      leaderboardName           string   required
        - The leaderboard name to fetch data for.
  
ISteamApps
----------
  GetAppList (version: 1)
  
  GetAppList (version: 2)
  
  GetServersAtAddress (version: 1)
    
    Parameters::

      addr                      string   required
        - IP or IP:queryport to list
  
  UpToDateCheck (version: 1)
    
    Parameters::

      appid                     uint32   required
        - AppID of game
      version                   uint32   required
        - The installed version of the game
  
ISteamCDN
---------
  SetClientFilters (version: 1)
    
    Parameters::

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
  GetCMList (version: 1)
    
    Parameters::

      cellid                    uint32   required
        - Client's Steam cell ID
      maxcount                  uint32   optional
        - Max number of servers to return
  
ISteamEconomy
-------------
  GetAssetClassInfo (version: 1)
    
    Parameters::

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
  
  GetAssetPrices (version: 1)
    
    Parameters::

      appid                     uint32   required
        - Must be a steam economy app.
      currency                  string   optional
        - The currency to filter for
      language                  string   optional
        - The user's local language
  
ISteamEnvoy
-----------
  PaymentOutNotification (version: 1)
  
  PaymentOutReversalNotification (version: 1)
  
ISteamNews
----------
  GetNewsForApp (version: 1)
    
    Parameters::

      appid                     uint32   required
        - AppID to retrieve news for
      count                     uint32   optional
        - # of posts to retrieve (default 20)
      enddate                   uint32   optional
        - Retrieve posts earlier than this date (unix epoch timestamp)
      maxlength                 uint32   optional
        - Maximum length for the content to return, if this is 0 the full content is returned, if it's less then a blurb is generated to fit.
  
  GetNewsForApp (version: 2)
    
    Parameters::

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
  PayPalPaymentsHubPaymentNotification (version: 1)
  
ISteamRemoteStorage
-------------------
  GetCollectionDetails (version: 1)
    
    Parameters::

      collectioncount           uint32   required
        - Number of collections being requested
      publishedfileids          uint64[] required
        - collection ids to get the details for
  
  GetPublishedFileDetails (version: 1)
    
    Parameters::

      itemcount                 uint32   required
        - Number of items being requested
      publishedfileids          uint64[] required
        - published file id to look up
  
  GetUGCFileDetails (version: 1)
    
    Parameters::

      appid                     uint32   required
        - appID of product
      steamid                   uint64   optional
        - If specified, only returns details if the file is owned by the SteamID specified
      ugcid                     uint64   required
        - ID of UGC file to get info for
  
ISteamUser
----------
  GetFriendList (version: 1)
    
    Parameters::

      key                       string   required
        - access key
      relationship              string   optional
        - relationship type (ex: friend)
      steamid                   uint64   required
        - SteamID of user
  
  GetPlayerBans (version: 1)
    
    Parameters::

      key                       string   required
        - access key
      steamids                  string   required
        - Comma-delimited list of SteamIDs
  
  GetPlayerSummaries (version: 1)
    
    Parameters::

      key                       string   required
        - access key
      steamids                  string   required
        - Comma-delimited list of SteamIDs
  
  GetPlayerSummaries (version: 2)
    
    Parameters::

      key                       string   required
        - access key
      steamids                  string   required
        - Comma-delimited list of SteamIDs (max: 100)
  
  GetUserGroupList (version: 1)
    
    Parameters::

      key                       string   required
        - access key
      steamid                   uint64   required
        - SteamID of user
  
  ResolveVanityURL (version: 1)
    
    Parameters::

      key                       string   required
        - access key
      url_type                  int32    optional
        - The type of vanity URL. 1 (default): Individual profile, 2: Group, 3: Official game group
      vanityurl                 string   required
        - The vanity URL to get a SteamID for
  
ISteamUserAuth
--------------
  AuthenticateUser (version: 1)
    
    Parameters::

      encrypted_loginkey        rawbinary required
        - Should be the users hashed loginkey, AES encrypted with the sessionkey.
      sessionkey                rawbinary required
        - Should be a 32 byte random blob of data, which is then encrypted with RSA using the Steam system's public key.  Randomness is important here for security.
      steamid                   uint64   required
        - Should be the users steamid, unencrypted.
  
  AuthenticateUserTicket (version: 1)
    
    Parameters::

      appid                     uint32   required
        - appid of game
      key                       string   required
        - access key
      ticket                    string   required
        - Ticket from GetAuthSessionTicket.
  
ISteamUserOAuth
---------------
  GetTokenDetails (version: 1)
    
    Parameters::

      access_token              string   required
        - OAuth2 token for which to return details
  
ISteamUserStats
---------------
  GetGlobalAchievementPercentagesForApp (version: 1)
    
    Parameters::

      gameid                    uint64   required
        - GameID to retrieve the achievement percentages for
  
  GetGlobalAchievementPercentagesForApp (version: 2)
    
    Parameters::

      gameid                    uint64   required
        - GameID to retrieve the achievement percentages for
  
  GetGlobalStatsForGame (version: 1)
    
    Parameters::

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
  
  GetNumberOfCurrentPlayers (version: 1)
    
    Parameters::

      appid                     uint32   required
        - AppID that we're getting user count for
  
  GetPlayerAchievements (version: 1)
    
    Parameters::

      appid                     uint32   required
        - AppID to get achievements for
      key                       string   required
        - access key
      l                         string   optional
        - Language to return strings for
      steamid                   uint64   required
        - SteamID of user
  
  GetSchemaForGame (version: 1)
    
    Parameters::

      appid                     uint32   required
        - appid of game
      key                       string   required
        - access key
      l                         string   optional
        - localized langauge to return (english, french, etc.)
  
  GetSchemaForGame (version: 2)
    
    Parameters::

      appid                     uint32   required
        - appid of game
      key                       string   required
        - access key
      l                         string   optional
        - localized language to return (english, french, etc.)
  
  GetUserStatsForGame (version: 1)
    
    Parameters::

      appid                     uint32   required
        - appid of game
      key                       string   required
        - access key
      steamid                   uint64   required
        - SteamID of user
  
  GetUserStatsForGame (version: 2)
    
    Parameters::

      appid                     uint32   required
        - appid of game
      key                       string   required
        - access key
      steamid                   uint64   required
        - SteamID of user
  
ISteamWebAPIUtil
----------------
  GetServerInfo (version: 1)
  
  GetSupportedAPIList (version: 1)
    
    Parameters::

      key                       string   optional
        - access key
  
ISteamWebUserPresenceOAuth
--------------------------
  PollStatus (version: 1)
    
    Parameters::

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
  GetGoldenWrenches (version: 2)
  
ITFPromos_205790
----------------
  GetItemID (version: 1)
    
    Parameters::

      promoid                   uint32   required
        - The promo ID to grant an item for
      steamid                   uint64   required
        - The Steam ID to fetch items for
  
  GrantItem (version: 1)
    
    Parameters::

      promoid                   uint32   required
        - The promo ID to grant an item for
      steamid                   uint64   required
        - The Steam ID to fetch items for
  
ITFPromos_440
-------------
  GetItemID (version: 1)
    
    Parameters::

      promoid                   uint32   required
        - The promo ID to grant an item for
      steamid                   uint64   required
        - The Steam ID to fetch items for
  
  GrantItem (version: 1)
    
    Parameters::

      promoid                   uint32   required
        - The promo ID to grant an item for
      steamid                   uint64   required
        - The Steam ID to fetch items for
  
ITFPromos_570
-------------
  GetItemID (version: 1)
    
    Parameters::

      promoid                   uint32   required
        - The promo ID to grant an item for
      steamid                   uint64   required
        - The Steam ID to fetch items for
  
  GrantItem (version: 1)
    
    Parameters::

      promoid                   uint32   required
        - The promo ID to grant an item for
      steamid                   uint64   required
        - The Steam ID to fetch items for
  
ITFPromos_620
-------------
  GetItemID (version: 1)
    
    Parameters::

      PromoID                   uint32   required
        - The promo ID to grant an item for
      steamid                   uint64   required
        - The Steam ID to fetch items for
  
  GrantItem (version: 1)
    
    Parameters::

      PromoID                   uint32   required
        - The promo ID to grant an item for
      steamid                   uint64   required
        - The Steam ID to fetch items for
  
ITFPromos_730
-------------
  GetItemID (version: 1)
    
    Parameters::

      PromoID                   uint32   required
        - The promo ID to grant an item for
      steamid                   uint64   required
        - The Steam ID to fetch items for
  
  GrantItem (version: 1)
    
    Parameters::

      PromoID                   uint32   required
        - The promo ID to grant an item for
      steamid                   uint64   required
        - The Steam ID to fetch items for
  
ITFPromos_841
-------------
  GetItemID (version: 1)
    
    Parameters::

      PromoID                   uint32   required
        - The promo ID to grant an item for
      steamid                   uint64   required
        - The Steam ID to fetch items for
  
  GrantItem (version: 1)
    
    Parameters::

      PromoID                   uint32   required
        - The promo ID to grant an item for
      steamid                   uint64   required
        - The Steam ID to fetch items for
  
IGameServersService
-------------------
  GetAccountList (version: 1)
  
    Gets a list of game server accounts with their logon tokens
    
    Parameters::

      key                       string   required
        - Access key
  
  CreateAccount (version: 1)
  
    Creates a persistent game server account
    
    Parameters::

      appid                     uint32   required
        - The app to use the account for
      key                       string   required
        - Access key
      memo                      string   required
        - The memo to set on the new account
  
  SetMemo (version: 1)
  
    This method changes the memo associated with the game server account. Memos do not affect the account in any way. The memo shows up in the GetAccountList response and serves only as a reminder of what the account is used for.
    
    Parameters::

      key                       string   required
        - Access key
      memo                      string   required
        - The memo to set on the new account
      steamid                   uint64   required
        - The SteamID of the game server to set the memo on
  
  ResetLoginToken (version: 1)
  
    Generates a new login token for the specified game server
    
    Parameters::

      key                       string   required
        - Access key
      steamid                   uint64   required
        - The SteamID of the game server to reset the login token of
  
  GetAccountPublicInfo (version: 1)
  
    Gets public information about a given game server account
    
    Parameters::

      key                       string   required
        - Access key
      steamid                   uint64   required
        - The SteamID of the game server to get info on
  
  GetServerSteamIDsByIP (version: 1)
  
    Gets a list of server SteamIDs given a list of IPs
    
    Parameters::

      key                       string   required
        - Access key
      server_ips                string   required
  
  GetServerIPsBySteamID (version: 1)
  
    Gets a list of server IP addresses given a list of SteamIDs
    
    Parameters::

      key                       string   required
        - Access key
      server_steamids           uint64   required
  
IPublishedFileService
---------------------
  QueryFiles (version: 1)
  
    Performs a search query for published files
    
    Parameters::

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
  RecordOfflinePlaytime (version: 1)
  
    Tracks playtime for a user when they are offline
    
    Parameters::

      play_sessions             {message} required
      steamid                   uint64   required
      ticket                    string   required
  
  GetRecentlyPlayedGames (version: 1)
  
    Gets information about a player's recently played games
    
    Parameters::

      count                     uint32   required
        - The number of games to return (0/unset: all)
      key                       string   required
        - Access key
      steamid                   uint64   required
        - The player we're asking about
  
  GetOwnedGames (version: 1)
  
    Return a list of games owned by the player
    
    Parameters::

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
  
  GetSteamLevel (version: 1)
  
    Returns the Steam Level of a user
    
    Parameters::

      key                       string   required
        - Access key
      steamid                   uint64   required
        - The player we're asking about
  
  GetBadges (version: 1)
  
    Gets badges that are owned by a specific user
    
    Parameters::

      key                       string   required
        - Access key
      steamid                   uint64   required
        - The player we're asking about
  
  GetCommunityBadgeProgress (version: 1)
  
    Gets all the quests needed to get the specified badge, and which are completed
    
    Parameters::

      badgeid                   int32    required
        - The badge we're asking about
      key                       string   required
        - Access key
      steamid                   uint64   required
        - The player we're asking about
  
  IsPlayingSharedGame (version: 1)
  
    Returns valid lender SteamID if game currently played is borrowed
    
    Parameters::

      appid_playing             uint32   required
        - The game player is currently playing
      key                       string   required
        - Access key
      steamid                   uint64   required
        - The player we're asking about
  
IEconService
------------
  GetTradeOffers (version: 1)
  
    Get a list of sent or received trade offers
    
    Parameters::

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
  
  GetTradeOffer (version: 1)
  
    Gets a specific trade offer
    
    Parameters::

      key                       string   required
        - Access key
      language                  string   required
      tradeofferid              uint64   required
  
  GetTradeOffersSummary (version: 1)
  
    Get counts of pending and new trade offers
    
    Parameters::

      key                       string   required
        - Access key
      time_last_visit           uint32   required
        - The time the user last visited.  If not passed, will use the time the user last visited the trade offer page.
  
  DeclineTradeOffer (version: 1)
  
    Decline a trade offer someone sent to us
    
    Parameters::

      key                       string   required
        - Access key
      tradeofferid              uint64   required
  
  CancelTradeOffer (version: 1)
  
    Cancel a trade offer we sent
    
    Parameters::

      key                       string   required
        - Access key
      tradeofferid              uint64   required
  
ICheatReportingService
----------------------
  ReportCheatData (version: 1)
  
    Reports cheat data. Only use on test account that is running the game but not in a multiplayer session.
    
    Parameters::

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
  ReportAccountRecoveryData (version: 1)
  
    Send account recovery data
    
    Parameters::

      install_config            string   required
      loginuser_list            string   required
      machineid                 string   required
      shasentryfile             string   required
  
  RetrieveAccountRecoveryData (version: 1)
  
    Send account recovery data
    
    Parameters::

      requesthandle             string   required