This plugin was built against GTM v1 and requires that certain GTM pieces be configured manually in GTM rather than using it straight out of the box.

---

Setup listeners in Google Tag Manager

* 6 Macros
    - Macro Name: page path
        - Macro Type: Data Layer Variable
        - Data Layer Variable Name: content-name
    - Macro Name: event category
        - Macro Type: Data Layer Variable
        - Data Layer Variable Name: target
    - Macro Name: event action
        - Macro Type: Data Layer Variable
        - Data Layer Variable Name: action
    - Macro Name: event label
        - Macro Type: Data Layer Variable
        - Data Layer Variable Name: target-properties
    - Macro Name: event value
        - Macro Type: Data Layer Variable
        - Data Layer Variable Name: value
    - Macro Name: event interaction type
        - Macro Type: Data Layer Variable
        - Data Layer Variable Name: interaction-type
* 2 Rules
    - Rule Name: events
        - Condition: {{event}} equals interaction
    - Rule Name: pageviews
        - Condition: {{event}} equals content-view
* 2 Tags
    - Tag Name: Events
        - Tag Type: Universal Analytics
        - Tracking ID: YourGoogleAnalyticsID
        - Track Type: Event
        - Category: {{event category}}
        - Action: {{event action}}
        - Label: {{event label}}
        - Value: {{event value}}
        - Non-Interaction Hit: {{event interaction type}}
        - Firing Rules: events
    - Tag Name: Pageviews
        - Tag Type: Universal Analytics
        - Tracking ID: YourGoogleAnalyticsID
        - Track Type: Page View
        - More settings
            - Basic Confiruration
                - Document Path: {{page path}}
        - Firing Rules: pageviews
