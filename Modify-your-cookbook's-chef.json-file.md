Your cookbook's chef.json file should be modified to match your VM template.

Specifically, the "authorization" section should be adjusted.  See below for an example using the root user:

```ruby
  "authorization": {
    "sudo": {
      "users": [
        "root"
        ],
      "passwordless": "true",
      "include_sudoers_d": "yes"
    }
  },
```