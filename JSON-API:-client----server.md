Todo:
Need to make a proper JSON

{"race": {"state": "START"}}

{"conf":..... }


  if (obj.containsKey("laps"))
  if (obj.containsKey("players"))
  if (obj.containsKey("gates"))
  if (obj.containsKey("light"))
  if (obj.containsKey("light_brightness"))

// todo: need to add a test for ID|position etc.. ?, or read/ask for a full array of names?
  if (obj.containsKey("names"))
  {
    JsonArray plrs = doc["conf"]["names"];
    for (JsonObject plr : plrs) {
        uiConfig.player[count].ID == plr["id"].as<long>();
        strlcpy(uiConfig.player[count].name, plr["name"] | "", sizeof(uiConfig.player[count].name));
        strlcpy(uiConfig.player[count].color, plr["color"] | "", sizeof(uiConfig.player[count].color));
    }