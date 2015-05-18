#SERVER API

Replies:

    {
      success: true|false,
      message: "details of reply (string)"
    }

##BEACONS

api/user/add

    {
      token: "token string",
      mac: "{00:00:00:00:00:00,12:13:13:13:13:13,..}.",
    }

##USERS

api/beacon/add

    {
      token: "token string",
      event: "event id",
      description: "description",
      mac: "mac",
      name: "name
    }