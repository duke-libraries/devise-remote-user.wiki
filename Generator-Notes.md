Inject into ApplicationController

```
before_filter :authenticate_user!

include DeviseRemoteUser::ControllerBehavior

def index
  render text: "You have reached your destination!"
end
```

Inject into User

`devise :remote_user_authenticatable` - replace `devise` line