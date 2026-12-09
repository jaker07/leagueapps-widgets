# LeagueApps Widgets

A WordPress plugin for showing LeagueApps data on your site. Each widget is available as both a **shortcode** and a **block**.

## Installation

**Requirements:** WordPress 6.1 or later and PHP 7.4 or later.

### Option 1: Upload a ZIP in the WordPress admin (easiest)

1. Make a ZIP of the plugin:
   - **From GitHub:** on the repository page, click **Code → Download ZIP**. If the repository is private, you need to be signed in to GitHub.
   - **From a local clone** (this gives a cleaner ZIP without development files):

     ```bash
     git archive --format=zip --prefix=leagueapps-widgets/ -o leagueapps-widgets.zip main
     ```
2. In WordPress, go to **Plugins → Add New Plugin → Upload Plugin**.
3. Choose the ZIP file and click **Install Now**.
4. Click **Activate Plugin**.

A ZIP downloaded from GitHub unpacks to a folder named `leagueapps-widgets-main`. That works fine. WordPress identifies the plugin by its header, not the folder name.

### Option 2: Copy the files to the server

1. Upload the plugin folder to `wp-content/plugins/leagueapps-widgets/` over SFTP or FTP, or with your host's file manager. `leagueapps-widgets.php` must be directly inside that folder.
2. In WordPress, go to **Plugins** and click **Activate** under **LeagueApps Widgets**.

### Option 3: WP-CLI

If you have shell access to the server:

```bash
wp plugin install /path/to/leagueapps-widgets.zip --activate
```

### Updating

The plugin doesn't update itself from WordPress.org. To install a new version, upload the new ZIP through **Plugins → Add New Plugin → Upload Plugin** and choose **Replace current with uploaded** when WordPress asks. Your settings are kept. Deleting the plugin from the Plugins screen removes its settings.

## Setup

1. Install and activate the plugin (see [Installation](#installation)).
2. Go to **Settings → LeagueApps** and enter your LeagueApps **Site ID** and **public API key**. The key is sent in the `la-api-key` header to `https://public.leagueapps.io`.
3. API responses are cached as transients. The default is 15 minutes. You can change that and clear the cache on the same settings page.

### More than one LeagueApps site

Some organizations have a separate LeagueApps site for each sport. To show data from several of them:

1. On **Settings → LeagueApps**, click **Add site** for each extra site and fill in a **label** (e.g. "Hockey"), its **site ID** and its **API key**. The **slug** is filled in from the label if you leave it blank (e.g. `hockey`).
2. Pick the site for each widget:
   - **Block:** choose it in the **LeagueApps site** dropdown in the block sidebar. The dropdown only appears once you have more than one site.
   - **Shortcode:** add `site="slug"`, e.g. `[leagueapps_standings sport="Hockey" site="hockey"]`.

The first site in the list is the default, and widgets without a `site` use it. If you only have one LeagueApps site, nothing changes for you. If you're upgrading from an earlier version, your existing site becomes the default automatically. Widgets store the slug, so you can change a site's ID or API key without editing any pages. Changing a slug, though, breaks widgets that use the old one. If a widget names a site that doesn't exist, administrators see an error and visitors see nothing.

## Widgets

### Standings

```
[leagueapps_standings sport="Soccer"]
[leagueapps_standings program_id="123456" ranking="points" show_scores="false"]
[leagueapps_standings sport="Hockey" site="hockey"]
```

Block: **LeagueApps Standings** (Widgets category). Its sidebar has the same options, with **Sport** and **Program** as dropdowns (see [Choosing a sport or program in the block editor](#choosing-a-sport-or-program-in-the-block-editor)).

| Attribute     | Default   | Notes |
|---------------|-----------|-------|
| `site`        | default site | Slug of a site from Settings → LeagueApps. Every widget has this option. |
| `sport`       | —         | Matches the program's sport in LeagueApps (case-insensitive). Shows every current program in that sport. |
| `program_id`  | —         | Show one program instead. |
| `ranking`     | `win_pct` | `win_pct` or `points` (3 for a win, 1 for a tie). |
| `show_ties`   | `true`    | Shows the T column. |
| `show_scores` | `true`    | Shows the PF / PA / Diff columns. |
| `title`       | program name | Overrides the heading. |

**How standings are calculated:** the LeagueApps Public API doesn't document a standings endpoint. Standings are worked out from completed games in `/v1/sites/{siteId}/programs/{programId}/schedule`, and teams come from `/programs/{programId}/teams`. Field names follow the [LeagueApps API documentation](https://leagueapps.notion.site/LeagueApps-API-Documentation-e32aa52e1b0a47bfa20e4c0563fafeca). A few alternative names are also accepted, in case responses differ. Adjust the mapping with the `leagueapps_widgets_game_fields` filter if needed (see `includes/class-schedule-data.php`). The schedule widget uses the same mapping. Deleted teams are skipped.

### Schedule

```
[leagueapps_schedule program_id="123456"]
[leagueapps_schedule program_id="123456" show="upcoming" limit="5"]
[leagueapps_schedule program_id="123456" team="Lions" show_location="false"]
[leagueapps_schedule program_id="123456" site="hockey"]
[leagueapps_schedule program_id="123456" include_practices="false"]
```

Block: **LeagueApps Schedule** (Widgets category). Its sidebar has the same options, with **Program** as a dropdown (see [Choosing a sport or program in the block editor](#choosing-a-sport-or-program-in-the-block-editor)).

| Attribute       | Default      | Notes |
|-----------------|--------------|-------|
| `site`          | default site | Slug of a site from Settings → LeagueApps. |
| `program_id`    | —            | Required. The program whose schedule to show. |
| `show`          | `all`        | `all` (soonest first), `upcoming` (soonest first) or `past` (most recent first). A game counts as past once it has a score or its start time has passed. |
| `limit`         | `0`          | Maximum number of entries. `0` shows all of them. |
| `team`          | —            | Only entries involving this team, by name (case-insensitive) or team ID. That team's name is shown in bold. |
| `include_games`     | `true`   | Include games. |
| `include_practices` | `true`   | Include practices. Set to `false` to hide them. |
| `include_events`    | `true`   | Include anything that isn't a game or practice, such as a photo day. |
| `show_location` | `true`       | Shows the location and field/court. |
| `show_results`  | `true`       | Shows scores, or "Canceled" / "Postponed". |
| `title`         | program name | Overrides the heading. |

**Event types:** each schedule entry counts as a game, a practice or another event. LeagueApps marks every schedule item with `scheduleItemType`: `STRUCTURED_GAME` items are games, and `EVENT` items have a `type` such as "Practice". Event types are matched by keyword, so "Practice" and "Team Practice" both count as practices, and any other event type is an "other event". For entries without `scheduleItemType`, `GAME`, `MATCH`, `SCRIMMAGE` and `PLAYOFF` count as games, and an entry with no type counts as a game if it has two teams. Adjust the keywords with the `leagueapps_widgets_event_type_keywords` filter. Practices are shown by their title, or "Practice", followed by the team, e.g. "Strength and Conditioning Practice · 14U Girls". Other events show their title. Standings only count games.

**Map links:** a location with a known address or coordinates is a link to a map. On iPhone, iPad and Mac it opens Apple Maps. On Android it opens the default maps app (or asks which one to use). Everywhere else, and without JavaScript, it opens a Google Maps search in a new tab. Addresses come from the site's `/v1/sites/{siteId}/locations` endpoint, matched to each entry by `locationId` (games), then by name (events only give the location name). Coordinates on a game (`latitude`/`longitude`) are added so device map apps can drop an exact pin. If an entry includes its own address, that's used instead. An event's `locationLabel` (e.g. "Enter on Amsterdam Ave") is shown after the location name. A location with only a name, such as "Back Lot", isn't linked, because a search for a bare name could point to the wrong place. Adjust the location field names with the `leagueapps_widgets_location_fields` filter if needed. Locations are only requested when the schedule shows them, and they're cached like other API responses.

**Times:** LeagueApps sends each game's and event's clock time labeled as UTC, as a number or as text such as `2026-10-15T18:30:00Z`. A 6:30 PM game arrives as 18:30 UTC, whatever the site's timezone. The plugin therefore reads these times as clock times in the WordPress timezone (**Settings → General**). If they were treated as real UTC, a Central-time site would show every game 5 hours early in daylight time and 6 hours early in winter. If your schedule times are ever off by exactly your UTC offset, switch **Settings → LeagueApps → LeagueApps times are** to "UTC timestamps".

Entries are grouped by day. Dates and times use the time zone, date format and time format from **Settings → General**. Games without a date are listed last under "Date to be announced". Canceled games are crossed out. Schedule entries without teams, such as a photo day, show their name instead of a matchup.

The layout adapts to the space it's in. In narrow spaces like phones and sidebars, the location moves under the matchup. In very narrow spaces, each game is stacked.

### Choosing a sport or program in the block editor

In both blocks, **Program** is a dropdown of the selected site's current programs, labelled with their sport (e.g. "Soccer: U10 Fall Soccer"). In the standings block, **Sport** is a dropdown of the sports those programs are in.

- The lists come from the site chosen in **LeagueApps site** on that block. Each block can use a different site.
- Changing a block's site reloads the lists for the new site and clears the selected sport and program, since they belong to one site.
- In the standings block, choosing a sport narrows the program list to that sport. If the selected program is in a different sport, it's cleared.
- A sport saved in different capitalization (e.g. `soccer` from a shortcode) still shows as selected, and nothing is rewritten.
- For a sport with no current programs, choose **Other sport (type it)…**. The standings will be empty until a program in that sport is current.
- Each site's list is fetched once per editor session and shared by every block and both dropdowns. On the server it's cached like other API responses.
- For a program that isn't listed, such as a past season, choose **Other program (enter ID)…** and type its ID. A saved block whose program isn't in the current list opens with the ID field showing.
- If the list can't be loaded (for example, a wrong API key), the sidebar shows the error and plain text fields instead.

The list comes from `GET /wp-json/leagueapps-widgets/v1/programs?site={slug}`, which is only available to logged-in users who can edit posts.

### Announcements

```
[leagueapps_announcements]
[leagueapps_announcements limit="3" content="titles"]
[leagueapps_announcements content="full" site="hockey" title="Hockey news"]
```

Block: **LeagueApps Announcements** (Widgets category). Its sidebar has the same options.

| Attribute      | Default   | Notes |
|----------------|-----------|-------|
| `site`         | default site | Slug of a site from Settings → LeagueApps. |
| `limit`        | `5`       | Maximum number of announcements. `0` shows all of them. |
| `content`      | `excerpt` | `excerpt` (title and the first 30 words), `full` (title and full text) or `titles` (titles only). |
| `show_date`    | `true`    | Shows each announcement's date. |
| `show_images`  | `true`    | Shows an announcement's image, if it has one (not in `titles` mode). |
| `hide_expired` | `true`    | Hides announcements whose end date has passed. Announcements without an end date always show. |
| `title`        | —         | A heading above the list. |

Announcements come from `/v1/sites/{siteId}/announcements`, newest first. Titles link to the announcement on LeagueApps when it gives a link, and excerpts end with a "Read more" link. Announcements without a title use the start of their text. In `full` mode, the announcement's HTML is limited to basic formatting (paragraphs, bold/italic, lists, links). Scripts, styles, images, embeds and `javascript:` links are removed.

The API documentation lists this endpoint but gives no sample response. Field names follow the documented blog endpoint (`title`, `summary`, `urlHtml`, `createdOn`, `imageUrl`), with fallbacks such as `message`, `body`, `endDate` and `url`. Adjust them with the `leagueapps_widgets_announcement_fields` filter if needed.

## Bold Builder

If [Bold Builder](https://wordpress.org/plugins/bold-page-builder/) is active, every LeagueApps widget is also a Bold Builder element. Nothing needs to be set up.

1. In Bold Builder's back-end or front-end editor, add an element to a column and pick **LeagueApps Schedule**, **LeagueApps Standings** or **LeagueApps Announcements**. Searching "LeagueApps" in the element list finds them.
2. Fill in the settings. The **General** tab has the site, program, sport and other options. The schedule's **Event types** tab chooses which kinds of entries to include. The **Display** tab has the show/hide options.

Differences from the block editor:

- **LeagueApps site** is a dropdown of your configured sites. It only appears once you have more than one.
- **Program ID** and **Sport** are typed, because Bold Builder's dropdowns can't change when another field changes. Use the program's ID number and the sport name as it appears in LeagueApps.
- Show/hide options are **Yes/No** dropdowns rather than checkboxes. A Bold Builder checkbox saves nothing when unchecked, so it couldn't turn off an option that defaults to on.

Bold Builder saves the same `[leagueapps_*]` shortcodes used everywhere else, so pages keep working if you stop using it. In its front-end editor, our elements can be selected, edited with a live preview, and saved like its own elements.

Developers can adjust the elements with the `leagueapps_widgets_bold_builder_element` and `leagueapps_widgets_bold_builder_params` filters.

## Adding a widget

1. Extend `LeagueApps_Widgets\Widget`. Implement `get_id()`, `get_title()`, `get_attributes()` (a schema) and `render( $atts )`.
2. Register it in `Plugin::__construct()`, or from another plugin:

```php
add_action( 'leagueapps_widgets_register', function ( $registry, $plugin ) {
    $registry->register( new My_Schedule_Widget() );
}, 10, 2 );
```

You get the shortcode `[leagueapps_{id}]`, the block `leagueapps-widgets/{id}` and, when Bold Builder is active, a Bold Builder element automatically. The block's sidebar controls are generated from the attribute schema, so no JavaScript is needed. Every widget also gets the `site` option automatically, so don't declare it yourself. To give a string attribute one of these dropdowns, add `'control' => 'program'` or `'control' => 'sport'` (and optionally `'empty_label'`) to its schema entry. Add `'filter_by' => 'sport'` to a program control to narrow it by a sport attribute.

To show a location in a new widget, use `Map_Link::html( $text, $location )`. It links the text to the device's maps app, using a location from `Schedule_Data::find_location()` or `Schedule_Data::location()`, and falls back to plain text when there's no address.

Inside `render()`, get the API client for the widget's chosen site and use `site_get( 'path' )` for any `/v1/sites/{siteId}/…` endpoint:

```php
public function render( array $atts ) {
    $api = $this->api( $atts );
    if ( is_wp_error( $api ) ) {
        return $this->render_error( $api );
    }
    $data = $api->site_get( 'locations' );
    // …
}
```

Outside a widget, `LeagueApps_Widgets\Plugin::instance()->api( 'hockey' )` returns the client for a site by slug (`''` for the default).

## Hooks

- `leagueapps_widgets_register` (action): register widgets.
- `leagueapps_widgets_api_base_url`: override the API host (e.g. for a LeagueApps test server).
- `leagueapps_widgets_local_clock_times`: whether schedule times are read as clock times in the site's timezone (default: true, unless the setting says "UTC timestamps").
- `leagueapps_widgets_request_timeout`: API request timeout in seconds (default 10).
- `leagueapps_widgets_error_cache_seconds`: how long a failed API request is remembered before retrying (default 60), so an outage doesn't slow every page view. Saving settings or clearing the cache retries right away.
- `leagueapps_widgets_shortcode_output`: a widget's shortcode HTML, after rendering (used to add Bold Builder's front-end editor markup).
- `leagueapps_widgets_bold_builder_element`, `leagueapps_widgets_bold_builder_params`: the Bold Builder element definition and its settings fields.
- `leagueapps_widgets_programs`: the normalized program list (`id`, `name`, `sport`) for a site, used by both widgets and the editor dropdown.
- `leagueapps_widgets_game_fields`: response field names for games and teams (standings and schedule).
- `leagueapps_widgets_excluded_game_states`: game states that are ignored.
- `leagueapps_widgets_standings_programs`, `leagueapps_widgets_standings_rows`, `leagueapps_widgets_standings_columns`: change the standings output.
- `leagueapps_widgets_announcement_fields`: response field names for announcements.
- `leagueapps_widgets_announcements`: the announcements a widget shows, after hiding expired ones and applying the limit.
- `leagueapps_widgets_announcement_excerpt_words`: excerpt length in words (default 30).
- `leagueapps_widgets_announcement_allowed_html`: HTML tags allowed in full-text announcements.
- `leagueapps_widgets_location_fields`: response field names for locations (name, address parts, coordinates).
- `leagueapps_widgets_link_location`: whether a location is linked to a map (default: when its address or coordinates are known).
- `leagueapps_widgets_event_type_keywords`: keywords that sort an entry's type into `game` or `practice` (anything else is `event`).
- `leagueapps_widgets_schedule_games`: change which games the schedule shows, after filtering, sorting and the limit.
- `leagueapps_widgets_schedule_date_format`: the date format for the schedule's day headings (default `l, ` plus the site's date format).

## Changelog

### 1.0.2

- **Fixed: the 1.0.1 time fix didn't apply when LeagueApps sends times as text.** 1.0.1 only corrected times sent as numbers (e.g. `1792089000000`). Times sent as text with a UTC marker (e.g. `"2026-10-15T18:30:00Z"` or `+00:00`) still showed 5–6 hours early, and the "LeagueApps times are" setting had no effect on them. The setting now applies to every format. With "Local clock times", a UTC-marked time is read as the clock time in the site's timezone. A time with a real offset (e.g. `-05:00`) is always shown as that exact time, and a date with no time stays on its day.

### 1.0.1

- **Fixed: schedule times were 5–6 hours early on sites outside UTC.** LeagueApps sends each game's and event's clock time labeled as UTC, so a 6:30 PM game arrives as 18:30 UTC. The plugin treated that as a true UTC time and converted it to the site's timezone, applying the offset twice. On a US Central site every time showed 5 hours early during daylight time (1:30 PM instead of 6:30 PM) and 6 hours early in winter. Schedule times are now read as clock times in the WordPress timezone (**Settings → General**), so they match LeagueApps in every season. This also corrects which games count as upcoming or past.
- **Added: a "LeagueApps times are" setting** under **Settings → LeagueApps → Game and event times**. It defaults to "Local clock times". Choose "UTC timestamps" only if your schedule times are off by exactly your timezone's UTC offset.
- Announcement dates are unchanged. No need to clear the plugin's cache after updating.

### 1.0.0

- First stable release: Standings, Schedule and Announcements widgets as blocks, shortcodes and Bold Builder elements; multiple LeagueApps sites; program and sport dropdowns in the block editor; map links for locations; event type filters; response caching.

## Releasing

1. Update the version in both places in `leagueapps-widgets.php`: the `Version:` header and `LAW_VERSION`. Commit and push.
2. On GitHub, go to **Releases → Draft a new release**. Create a tag such as `v1.1.0` on `main`, write the notes and publish.
3. The **Release ZIP** workflow (`.github/workflows/release.yml`) then:
   - checks that the tag matches the plugin version,
   - checks PHP and JavaScript syntax,
   - builds `leagueapps-widgets-<version>.zip` and attaches it to the release.

   If the version doesn't match the tag, the workflow fails and no ZIP is attached. To rebuild the ZIP for an existing release, run the workflow from the **Actions** tab and enter the tag.

## Development

In Claude Code cloud sessions, the `.claude/settings.json` SessionStart hook runs `wp-start`. It starts a local WordPress at http://localhost:8080 with this plugin linked and active. That's a disposable development site inside the session's container; its default login is admin/admin and it isn't reachable from the internet.
