# Syncing Spaces API's
Syncing Spaces API's can be used to show loading indicator or wait till they are completed to after login. These api's are available from v3.8.0 onwards


# Syncing Spaces API Examples
1. Registering a onInitialSpacesSyncCompleted listener 

    ```swift
    webex.onInitialSpacesSyncCompleted = { 
        // Spaces sync completed 
    }
    ```

2. Registering a onSyncingSpacesStatusChanged listener

    ```swift
     webex.spaces.onSyncingSpacesStatusChanged = { isSpacesSyncInProgress in
        // true if Spaces Sync is InProgress
        // false if Spaces Sync is completed
     }
    ```
3. Getting isSpacesSyncCompleted status

    ```swift
     webex.spaces.isSpacesSyncCompleted 
     // true if Spaces Sync is completed
     // false if Spaces Sync is InProgress
    ```