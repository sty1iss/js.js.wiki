# Tab
## Options
|Property|Value|Default|Purpose|
|---|---|---|---|
|tab|selector|.tab-i|
|button|selector||
|type|plain, modern, order|modern|
|timer|seconds||automatic change time to next entry|
|text-prev|text||
|text-page|text||
|text-next|text||
|touch-all|Boolean||using the tab wrapper to responsible target for touch.
## HTML Side
    <tag data-tab="selector for entries">

## Script Side

    <script>
    js(selector).tab({
        'tab': 'selector for entries'
    });
    </script>