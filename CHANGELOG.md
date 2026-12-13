### Changelog

* 2026/12/13: Respond to unsupported HTTP methods with a quiet 405 and stop reporting Grape 4xx client errors (`405`, `Not Found`, parameter validation) to New Relic ([#322](https://github.com/dblock/slack-strava/pull/322)) - [@dblock](https://github.com/dblock), [@Claude](https://claude.com/claude-code).
* 2026/12/09: Update strava-ruby-client to 3.3.0, which retries Strava requests that fail with 502, 503, 504, 597 or a connection error ([#321](https://github.com/dblock/slack-strava/pull/321)) - [@dblock](https://github.com/dblock).
* 2026/11/25: Remove Renovate; dependencies are updated in periodic dependency sweeps ([#319](https://github.com/dblock/slack-strava/pull/319)) - [@dblock](https://github.com/dblock).
* 2026/11/20: Update rack to 3.2.9 and httparty to 0.25.0 ([#318](https://github.com/dblock/slack-strava/pull/318)) - [@dblock](https://github.com/dblock).
* 2026/11/20: Update dependencies to their latest minor versions on Ruby 4.0.10, including Faraday 2.15.1, Mongo 2.26.2, RSpec 3.13.7, RuboCop AST 1.53.0, and WebMock 3.36.0 ([#317](https://github.com/dblock/slack-strava/pull/317)) - [@dblock](https://github.com/dblock), [@Claude](https://claude.ai).
* 2026/11/19: Upgrade Ruby to 4.0.10, synchronize the lockfile so frozen dependency installation succeeds, and include the Addressable, Hashdiff, RegexpParser, RuboCop, Selenium WebDriver, and WebMock updates from [#315](https://github.com/dblock/slack-strava/pull/315) ([#316](https://github.com/dblock/slack-strava/pull/316)) - [@dblock](https://github.com/dblock), [@Copilot](https://github.com/apps/copilot-swe-agent).
* 2026/10/27: Preserve original Strava and Slack failures when an API error has no response instead of masking them with a nil-response exception during activity delivery ([#299](https://github.com/dblock/slack-strava/pull/299)) - [@dblock](https://github.com/dblock), [@Copilot](https://github.com/apps/copilot-swe-agent).
* 2026/10/25: Upgrade slack-ruby-bot-server to 2.3 and rack-server-pages to 0.3; version website assets and nested ribbon artwork with revalidating template caching while preserving OAuth, payments, and API behavior - [@dblock](https://github.com/dblock), [@Copilot](https://github.com/apps/copilot-swe-agent).
* 2026/10/25: Improve test coverage from 92.18% to 98.84%, covering maintenance jobs, OAuth tokens, webhooks, API pagination, subscription recovery, activity delivery, and settings permissions; upload CI coverage to Coveralls and display a live coverage badge ([#298](https://github.com/dblock/slack-strava/pull/298)) - [@dblock](https://github.com/dblock), [@Copilot](https://github.com/apps/copilot-swe-agent).
* 2026/10/24: Deactivate inactive Slack installations once, stop repeated activity delivery failures, and preserve pending activities for reinstallation ([#297](https://github.com/dblock/slack-strava/pull/297)) - [@dblock](https://github.com/dblock), [@Copilot](https://github.com/apps/copilot-swe-agent).
* 2026/10/24: Redesign all website pages with shared navigation, fixed orange ribbon artwork derived from the logo, transparent branding, crisp install buttons, and expandable help while preserving OAuth and payment flows - [@dblock](https://github.com/dblock), [@Copilot](https://github.com/apps/copilot-swe-agent).
* 2026/10/23: Upgrade Ruby to 4.0.9 and refresh dependencies, leaving Stripe dependencies unchanged - [@dblock](https://github.com/dblock), [@Copilot](https://github.com/apps/copilot-swe-agent).
* 2026/09/16: Add SimpleCov test coverage reporting and a coverage badge to the README - [@dblock](https://github.com/dblock), [@Copilot](https://github.com/apps/copilot-swe-agent).
* 2026/08/29: Improved SEO for public marketing pages with social metadata, noindex transactional pages, and a sitemap - [@dblock](https://github.com/dblock), [@Copilot](https://github.com/apps/copilot-swe-agent).
* 2026/08/21: Moved ruby version to a single `.ruby-version` file read by Gemfile and auto-detected by `ruby/setup-ruby` in CI workflows, and added a Renovate `ruby-version` datasource rule so future ruby bumps update everything in one PR - [@dblock](https://github.com/dblock), [@Copilot](https://github.com/apps/copilot-swe-agent).
* 2026/08/02: Removed all club code (Club model, ClubActivity model, `/slava clubs` command, sync loop) - [@dblock](https://github.com/dblock), [@Copilot](https://github.com/apps/copilot-swe-agent).
* 2026/06/27: Upgraded ruby to 4.0.5, nokogiri to 1.19.4 (security), faraday to 2.14.3, concurrent-ruby to 1.3.7, rubocop-capybara to 3.0.0 - [@dblock](https://github.com/dblock), [@Copilot](https://github.com/apps/copilot-swe-agent).
* 2026/06/04: Disabled club activity syncing (Strava Club Activities API removed September 1, 2026), removed dead sync code, notify club channels once that syncing has stopped - [@dblock](https://github.com/dblock), [@Copilot](https://github.com/apps/copilot-swe-agent).
* 2026/06/04: Strava is removing the Club Activities API on September 1, 2026. Blocked new club connections, show a deprecation notice in all club-related commands, and notify existing club channels once on next sync - [@dblock](https://github.com/dblock), [@Copilot](https://github.com/apps/copilot-swe-agent).
* 2026/05/03: Throttle past due subscription notifications to at most once every 72 hours - [@dblock](https://github.com/dblock), [@Copilot](https://github.com/apps/copilot-swe-agent).
* 2026/05/03: Fixed repeated 404 errors from Strava when trying to rebrag an activity that was deleted and already unbragged - [@dblock](https://github.com/dblock), [@Copilot](https://github.com/apps/copilot-swe-agent).
* 2026/05/02: Fixed `Team#subscription_info` failing with `NoMethodError: undefined method 'sources'` on `Stripe::Customer` in stripe 13.5.1 by using `Stripe::Customer.list_sources` - [@dblock](https://github.com/dblock), [@Copilot](https://github.com/apps/copilot-swe-agent).
* 2026/04/20: Raise a descriptive error when Slack OAuth returns `ok: false`, or when an Enterprise Grid install is attempted - [@dblock](https://github.com/dblock), [@Copilot](https://github.com/apps/copilot-swe-agent).
* 2026/04/20: Extended `stats` command to accept date expressions: year (e.g. `stats 2024`), period aliases (`weekly`, `monthly`, `quarterly`, `yearly`), and natural language ranges (e.g. `stats since January`, `stats last week`) - [@dblock](https://github.com/dblock), [@Copilot](https://github.com/apps/copilot-swe-agent).
* 2026/04/19: Automatically display pace for run/walk/swim/hike activities and speed for ride/bike activities when using default fields - [@dblock](https://github.com/dblock), [@Copilot](https://github.com/apps/copilot-swe-agent).
* 2026/04/19: Added `set threads activity` to post a summary to channel with full details in a thread reply, updating and deleting both messages as the activity changes - [@dblock](https://github.com/dblock), [@Copilot](https://github.com/apps/copilot-swe-agent).
* 2026/04/11: Added `set temperature f|c|both|auto` to control temperature units independently from distance units - [@dblock](https://github.com/dblock), [@Copilot](https://github.com/apps/copilot-swe-agent).
* 2026/04/11: Added `set temperature f|c|both|auto` to control temperature units independently from distance units - [@dblock](https://github.com/dblock), [@Copilot](https://github.com/apps/copilot-swe-agent).
* 2026/04/11: Return a 1x1 transparent pixel instead of a 404/403 error when activity maps are not found or have expired - [@dblock](https://github.com/dblock), [@Copilot](https://github.com/apps/copilot-swe-agent).
* 2026/04/11: Upgraded Ruby to 4.0.2, puma to 8.0.0, addressable to 2.9.0, stripe to 13.5.1, stripe-ruby-mock to 5.0.0 - [@dblock](https://github.com/dblock), [@Copilot](https://github.com/apps/copilot-swe-agent).
* 2026/03/20: Added per-channel settings for maps, threads, fields, units, and userlimit - admin `set` in a channel overrides team defaults - [@dblock](https://github.com/dblock).
* 2026/03/20: Added `set activities` to limit activity types posted in a channel - [@dblock](https://github.com/dblock).
* 2026/03/20: Added per-channel sync setting, users can `set sync true|false` in a channel - [@dblock](https://github.com/dblock).
* 2026/03/20: Upgraded to Ruby 4.0.1 - [@dblock](https://github.com/dblock).
* 2026/03/19: Added `set timezone auto` to auto-detect timezone from user activities - [@dblock](https://github.com/dblock).
* 2026/03/19: Group virtual and non-virtual activities (e.g. VirtualRide and Ride) in leaderboards - [@dblock](https://github.com/dblock).
* 2026/03/19: Added `set userlimit` and `set channellimit` to limit max activities posted per user/channel per day - [@dblock](https://github.com/dblock).
* 2026/03/19: Added `set timezone` - [@dblock](https://github.com/dblock).
* 2025/10/14: Fixed posting activities with descriptions exceeding Slack block limits - [@dblock](https://github.com/dblock).
* 2025/10/14: Added Device and Gear - [@dblock](https://github.com/dblock).
* 2025/09/29: Upgraded to Ruby 3.4.6 - [@dblock](https://github.com/dblock).
* 2025/07/13: Fixed missing calories - [@dblock](https://github.com/dblock).
* 2025/05/25: Assign medals based on rank within an activity type - [@JonEHolland](https://github.com/JonEHolland), [@dblock](https://github.com/dblock).
* 2025/04/19: Fixed activity titles with emojis on mobile - [@dblock](https://github.com/dblock).
* 2025/03/29: Added `set retention` - [@dblock](https://github.com/dblock).
* 2025/03/29: Added leaderboard ranges - [@dblock](https://github.com/dblock).
* 2024/11/29: Disable club sync on `invalid_auth` or `not_in_channel` - [@dblock](https://github.com/dblock).
* 2024/11/23: Include primary activity photo - [@dblock](https://github.com/dblock).
* 2024/11/23: Render activities as blocks - [@dblock](https://github.com/dblock).
* 2024/11/10: Added medal field - [@dblock](https://github.com/dblock).
* 2024/10/09: Upgraded to Ruby 3.3.5 - [@dblock](https://github.com/dblock).
* 2024/10/09: Fixed incorrect local time - [@dblock](https://github.com/dblock).
* 2024/10/05: Upgraded to open-weather-ruby-client 0.5.0, using OneCall API 3.0 - [@dblock](https://github.com/dblock).
* 2024/09/29: Upgraded to Ruby 3.3.3 - [@dblock](https://github.com/dblock).
* 2024/07/28: Fixed syncing activities that are created out of order - [@dblock](https://github.com/dblock).
* 2024/07/21: Remove deleted activities from Slack - [@dblock](https://github.com/dblock).
* 2024/07/21: Added resubscribe - [@dblock](https://github.com/dblock).
* 2024/07/14: Fixed error handling during updates for multiple identical users across teams - [@dblock](https://github.com/dblock).
* 2024/07/07: Fixed duplicate activities from concurrent updates - [@dblock](https://github.com/dblock).
* 2024/02/17: Added `leaderboard` - [@dblock](https://github.com/dblock).
* 2024/01/07: Added Title, Description, Url, User, Athlete and Date field options - [@dblock](https://github.com/dblock).
* 2023/01/21: Upgraded to Ruby 2.7.7 - [@dblock](https://github.com/dblock).
* 2022/07/16: Fixed [#112](https://github.com/dblock/slack-strava/issues/112), handle archived channels - [@dblock](https://github.com/dblock).
* 2022/07/16: [#137](https://github.com/dblock/slack-strava/issues/137), Added `set units imperial` and `set units metric` - [@dblock](https://github.com/dblock).
* 2022/07/16: Fixed [#136](https://github.com/dblock/slack-strava/issues/136), Mongo::Error::OperationFailure: [11000]: E11000 duplicate key error - [@dblock](https://github.com/dblock).
* 2022/06/22: Fixed [#133](https://github.com/dblock/slack-strava/issues/133), improve fetching channels list - [@dblock](https://github.com/dblock).
* 2021/06/24: Do not brag activities for the first time on updates - [@dblock](https://github.com/dblock).
* 2021/06/24: Fixed club subscriptions on multiple channels - [@dblock](https://github.com/dblock).
* 2021/04/01: Do not store activities for more than 30 days - [@dblock](https://github.com/dblock).
* 2021/01/08: Mark unfurled activities bragged, and do not reset `activities_at` to the past - [@dblock](https://github.com/dblock).
* 2021/01/03: Added support for posting into private channels - [@dblock](https://github.com/dblock).
* 2020/11/08: Flush club activities out to prevent old activities on a new connection - [@dblock](https://github.com/dblock).
* 2020/07/13: Don't post activities for teams with expired subscriptions - [@dblock](https://github.com/dblock).
* 2020/07/09: Swapped Puma for Unicorn and fixed map posting - [@dblock](https://github.com/dblock).
* 2020/07/08: Improve performance of map database lookups - [@dblock](https://github.com/dblock).
* 2020/06/26: Brag or rebrag the activity being updated when pushed from Strava - [@dblock](https://github.com/dblock).
* 2020/06/26: Repost activities that flip privacy settings - [@dblock](https://github.com/dblock).
* 2020/06/25: Toggle whether to sync followers only activities - [@dblock](https://github.com/dblock).
* 2020/06/05: Added setting units to `both` - [@dblock](https://github.com/dblock).
* 2020/05/05: Do not post private activities coming from club feeds when user is also connected - [@dblock](https://github.com/dblock).
* 2020/05/17: Added current weather field - [@dblock](https://github.com/dblock).
* 2020/05/07: Do not post activities for users deactivated in Slack - [@dblock](https://github.com/dblock).
* 2020/04/19: Inform admins and users on restricted channel errors - [@dblock](https://github.com/dblock).
* 2020/04/18: Fixed missing club activities - [@dblock](https://github.com/dblock).
* 2020/04/16: Help users through authorization problems - [@dblock](https://github.com/dblock).
* 2020/04/02: Added team `stats` that returns stats in channel - [@dblock](https://github.com/dblock).
* 2020/03/29: Added Default fields setting - [@dblock](https://github.com/dblock).
* 2020/03/29: Prevent non-admins from changing global team settings - [@dblock](https://github.com/dblock).
* 2020/03/29: Added Max Speed, Elevation, Heart Rate, Max Heart Rate, PR Count and Calories - [@dblock](https://github.com/dblock).
* 2020/03/28: Sync Strava events in near-real-time - [@dblock](https://github.com/dblock).
* 2019/03/22: Added unsubscribe - [@dblock](https://github.com/dblock).
* 2019/03/11: Don't sync old activities when reconnecting or toggling sync - [@dblock](https://github.com/dblock).
* 2019/01/18: Unfurl Strava URLs - [@dblock](https://github.com/dblock).
* 2019/01/05: Added `/slava connect` and `/slava disconnect` - [@dblock](https://github.com/dblock).
* 2019/01/05: Added `set sync` to enable/disable sync - [@dblock](https://github.com/dblock).
* 2018/11/27: Do not duplicate notifications from users and clubs - [@dblock](https://github.com/dblock).
* 2018/12/08: Update activities in Slack during the next 24 hours - [@dblock](https://github.com/dblock).
* 2018/10/08: Announce when someone connects to Strava - [@dblock](https://github.com/dblock).
* 2018/10/08: Only send activities since user joined a channel - [@dblock](https://github.com/dblock).
* 2018/06/05: Added `set fields` to choose which fields to display - [@dblock](https://github.com/dblock).
* 2018/06/05: Display both speed and pace - [@dblock](https://github.com/dblock).
* 2018/05/28: Update activity labels according to the strava API - [@gmiossec](https://github.com/gmiossec).
* 2018/05/28: Ride activities pace is displayed in km/h if units is km - [@gmiossec](https://github.com/gmiossec).
* 2018/05/24: Swim activities are displayed in meters if units is km - [@gmiossec](https://github.com/gmiossec).
* 2018/05/12: Fixed [#37](https://github.com/dblock/slack-strava/issues/037), don't list clubs from /slava clubs unless bot is a member of the channel - [@dblock](https://github.com/dblock).
* 2018/05/11: List club channels and provide instructions for connecting clubs in /slava clubs - [@dblock](https://github.com/dblock).
* 2018/05/10: Fixed trying and failing to resend club activities if a bot was kicked out of a channel - [@dblock](https://github.com/dblock).
* 2018/05/10: Fixed [#36](https://github.com/dblock/slack-strava/issues/036), a user who didn't connect right away gets all their old activities synced up - [@dblock](https://github.com/dblock).
* 2018/05/07: Don't sync private activities - [@dblock](https://github.com/dblock).
* 2018/05/01: Lowered bot price to $9.99/yr - [@dblock](https://github.com/dblock).
* 2018/04/27: Added support for clubs with `/slava clubs` - [@dblock](https://github.com/dblock).
* 2018/04/23: Added `disconnect` for users - [@dblock](https://github.com/dblock).
* 2018/04/23: Separated `help` and `info`, removed GIFs - [@dblock](https://github.com/dblock).
* 2018/04/18: Display miles logged on the web - [@dblock](https://github.com/dblock).
* 2018/04/15: Welcome users after the bot is installed  - [@dblock](https://github.com/dblock).
* 2018/04/14: Only post into channels with both the user and the bot  - [@dblock](https://github.com/dblock).
* 2018/04/06: Support swims with distances in yards - [@dblock](https://github.com/dblock).
* 2018/04/05: Added activity emoji - [@dblock](https://github.com/dblock).
* 2018/04/05: Display date/time of runs - [@dblock](https://github.com/dblock).
* 2018/04/05: Support time elapsed, moving time and elevation - [@dblock](https://github.com/dblock).
* 2018/03/28: Initial public release - [@dblock](https://github.com/dblock).
