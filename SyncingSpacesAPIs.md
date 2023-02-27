Syncing Spaces API's can be used to show loading indicator or wait till they are completed after login. These api's are available from v3.8.0 onwards


# Syncing Spaces API Examples
1. Registering an onInitialSpacesSyncCompleted listener 

This needs to be performed only after the login is successful.

    ```swift
    webex.onInitialSpacesSyncCompleted = { 
        // Spaces sync completed 
    }
    ```

2. Registering a onSyncingSpacesStatusChanged listener

This can be checked before making any operations on the spaces like loading messages in a space or making a space call.

    ```swift
     webex.spaces.onSyncingSpacesStatusChanged = { isSpacesSyncInProgress in
        // true if Spaces Sync is InProgress
        // false if Spaces Sync is completed
     }
    ```
3. Getting isSpacesSyncCompleted status

This can be checked before making any operations on the spaces like loading messages in a space or making a space call.

    ```swift
     webex.spaces.isSpacesSyncCompleted 
     // true if Spaces Sync is completed
     // false if Spaces Sync is InProgress
    ```