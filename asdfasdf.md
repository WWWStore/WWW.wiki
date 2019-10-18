    if(req.headers.authorization) {
      try {
        let [authType, authString] = (req.headers.authorization || '').split(/\s+/);
        switch(authType.toLowerCase()) {
        case 'basic':
          return await _authBasic(authString);
        case 'bearer':
          return await _authBearer(authString);
        default:
          return await _authError();
        }
      }
      catch(err) {
        return await _authError(err);
      }
    } else if (req.cookies) {
      console.log(req.cookies);
    } else {
      User.create({
        username: `NONUSER-${uuid()}`,
        password: uuid(),
      })
        .then(_authenticate);
    }