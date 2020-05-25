![Craft Oh Dear CLI](https://github.com/webhubworks/craft-ohdear/blob/master/resources/img/screenshots/cli.jpg)

# List maintenance periods

Retrieve all past, active and scheduled maintenance periods by using the following command:

```bash
./craft oh-dear/maintenance/list
```

# Start and stop maintenance periods

> You may use these commands during deployment in order to avoid Oh Dear notifications.

Start a maintenance period by using the the following command:

```bash
# Stops automatically after the default duration of 1 hour
./craft oh-dear/maintenance/start

# Passing a number in seconds stops the maintenance periods after that amount of time
./craft oh-dear/maintenance/start 1800
```

Stop a maintenance period by using the the following command:

```bash
./craft oh-dear/maintenance/stop
```

This command sets the end date of the currently active maintenance period to now. (It doesn't delete it.)

# Enable and disable checks

Enable and disable individual checks by using the following command:

```bash
# Enable the Uptime check
./craft oh-dear/check/enable -t uptime

# Or disable multiple checks
./craft oh-dear/check/disable -t uptime,broken-links,mixed-content
```

# Request new check runs

Request new check runs by using the following command:

```bash
# Request new Uptime check run
./craft oh-dear/check/request-run -t uptime

# Request multiple check runs
./craft oh-dear/check/request-run -t uptime,broken-links,mixed-content
```