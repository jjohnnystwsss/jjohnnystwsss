<p align="center"><img src="assets/metro.svg" width="100%" alt="A metro map of my open-source contributions: five lines (finance, Taiwan, science, dev tools, apps), one station per project that merged my pull requests."></p>

### Hi, I'm Johnny 👋

**Quant research · Energy · EdTech · Open-source contributor**

I fix bugs and add features in other people's projects, mostly in Python and TypeScript. On the map above, each line is a field and each station is a project that merged my work; an interchange is a project that belongs to two fields.

- 📈 Quantitative research in Python
- ☀️ Energy: interested in solar and nuclear power
- 🎓 EdTech: building learning materials and tools for students

#### Lines

<details>
<summary><b>F · Finance line 金融量化線</b> · 15 stations, 25 merged PRs</summary>

| Station | What I did |
|---|---|
| [ranaroussi/yfinance](https://github.com/ranaroussi/yfinance) · 26k★ | Drop the empty weekend and overnight rows from 30-minute price history; accept numpy integers and `numpy.datetime64` as start/end dates; accept a tuple or set of symbols in `Tickers` ([#3053](https://github.com/ranaroussi/yfinance/pull/3053), [#3054](https://github.com/ranaroussi/yfinance/pull/3054), [#3055](https://github.com/ranaroussi/yfinance/pull/3055)) |
| [statsmodels/statsmodels](https://github.com/statsmodels/statsmodels) · 12k★ ⇄ S | New feature: preliminary ARMA estimation with the innovations algorithm, so `ARIMA.fit(method="innovations")` also works with AR terms; `innovations()` now honors `demean=False` ([#11229](https://github.com/statsmodels/statsmodels/pull/11229), [#11235](https://github.com/statsmodels/statsmodels/pull/11235)) |
| [wealthfolio/wealthfolio](https://github.com/wealthfolio/wealthfolio) · 10k★ | Count new crypto prices in the current total of this local-first investment tracker as soon as the UTC day starts; in time zones behind UTC, they were ignored until local midnight ([#3159](https://github.com/wealthfolio/wealthfolio/pull/3159)) |
| [FinancePy-Org/FinancePy](https://github.com/FinancePy-Org/FinancePy) · 3k★ | New feature: fit interest-rate models to market option prices, with a general calibration framework and Hull-White as the first model ([#500](https://github.com/FinancePy-Org/FinancePy/pull/500)); price autocallable and Phoenix structured notes ([#504](https://github.com/FinancePy-Org/FinancePy/pull/504)); add a Libor market model that calibrates to swaptions ([#663](https://github.com/FinancePy-Org/FinancePy/pull/663)); price swaptions, caps and floors with the two-factor G2++ model and calibrate it ([#670](https://github.com/FinancePy-Org/FinancePy/pull/670)); value Bermudan swaptions in that model by least squares Monte Carlo ([#665](https://github.com/FinancePy-Org/FinancePy/pull/665)). |
| [FinMind/FinMind](https://github.com/FinMind/FinMind) · 3k★ ⇄ T | Size candlestick-chart subplots evenly when all indicator panels are on, so they no longer squeeze together ([#491](https://github.com/FinMind/FinMind/pull/491)) |
| [TA-Lib/ta-lib](https://github.com/TA-Lib/ta-lib) · 2k★ ⇄ D | Make ranged indicator calls on the npm package's WASM path copy only the bars they read: a last-bar ATR call over a million bars went from 589 µs to 0.4 µs ([#612](https://github.com/TA-Lib/ta-lib/pull/612)) |
| [easystats/performance](https://github.com/easystats/performance) · 1k★ | New feature: robust fit indices (scaled chi-square, robust CFI, TLI and RMSEA) for lavaan structural equation models in `model_performance()` and `compare_performance()` ([#1029](https://github.com/easystats/performance/pull/1029)) |
| [bashtage/linearmodels](https://github.com/bashtage/linearmodels) · 1k★ | New feature: clustered weights and clustered standard errors for system GMM in this panel and instrumental-variable regression library ([#967](https://github.com/bashtage/linearmodels/pull/967)); asset pricing models now use the t and F distributions when `debiased=True`, instead of the normal and chi-squared ([#965](https://github.com/bashtage/linearmodels/pull/965)) |
| [rsheftel/pandas_market_calendars](https://github.com/rsheftel/pandas_market_calendars) · 1k★ ⇄ T | New feature: Taiwan Futures Exchange (TAIFEX) calendars, with the after-hours session counted toward the next trading day ([#536](https://github.com/rsheftel/pandas_market_calendars/pull/536)) |
| [1200wd/bitcoinlib](https://github.com/1200wd/bitcoinlib) | Make signing in this Bitcoin library keep going over the other inputs and keys when one of them cannot be signed, instead of stopping at the first one ([#540](https://github.com/1200wd/bitcoinlib/pull/540)) |
| [abstractqqq/polars_ds_extension](https://github.com/abstractqqq/polars_ds_extension) | New feature: quantile regression (`pds.quantile_reg`) in this Polars data-science extension, fitting the median or any other quantile in eager, lazy and grouped queries ([#498](https://github.com/abstractqqq/polars_ds_extension/pull/498)) |
| [igerber/diff-diff](https://github.com/igerber/diff-diff) | Make the heterogeneity test of the de Chaisemartin–D'Haultfœuille estimator in this difference-in-differences library use HC2 standard errors, as R does; they used to be far too small when only a few treated units have the covariate ([#1136](https://github.com/igerber/diff-diff/pull/1136)); new feature: when parallel trends may fail by a bounded amount, HonestDiD's relative-magnitudes intervals now follow the method of the paper, because the old 95% interval could cover the true effect less often than that ([#1360](https://github.com/igerber/diff-diff/pull/1360)); its combined method is now the combination of smoothness and relative magnitudes that the paper defines, not the overlap of two separate intervals ([#1469](https://github.com/igerber/diff-diff/pull/1469)) |
| [py-econometrics/pyfixest](https://github.com/py-econometrics/pyfixest) | Let the Romano-Wolf and Westfall-Young corrections use randomization inference with more draws than there are cluster sign combinations, which used to raise an error in this fixed-effects regression package ([#2255](https://github.com/py-econometrics/pyfixest/pull/2255)) |
| [JuliaStats/HypothesisTests.jl](https://github.com/JuliaStats/HypothesisTests.jl) | Print the Augmented Dickey-Fuller critical values as plain numbers, which showed as `adjoint([...])` on Julia 1.12+ ([#406](https://github.com/JuliaStats/HypothesisTests.jl/pull/406)) |
| [jeffgortmaker/pyblp](https://github.com/jeffgortmaker/pyblp) | New feature: standard errors clustered along two or more dimensions at once (e.g. market and firm) in this demand-estimation package for economists ([#204](https://github.com/jeffgortmaker/pyblp/pull/204)). |

</details>

<details>
<summary><b>T · Taiwan line 台灣線</b> · 9 stations, 10 merged PRs</summary>

| Station | What I did |
|---|---|
| [BYVoid/OpenCC](https://github.com/BYVoid/OpenCC) · 10k★ | Keep 棱 in Taiwan dialect words such as 焦棱 and 撲棱 when converting to Taiwan standard characters, and write the plant names 菠稜菜 and 波稜菜 with 稜 as the Ministry of Education dictionary does ([#1532](https://github.com/BYVoid/OpenCC/pull/1532)) |
| [WenyuChiou/awesome-agentic-ai-zh](https://github.com/WenyuChiou/awesome-agentic-ai-zh) · 9k★ ⇄ D | Add the safety note that opens each category of the MCP / Skills catalog to the English and Simplified Chinese versions, where 15 of the 17 were missing ([#387](https://github.com/WenyuChiou/awesome-agentic-ai-zh/pull/387)); write the section on what to check before dispatching a subagent (tools, permission mode, turn limit), tested on real Claude Code runs, in all three languages ([#393](https://github.com/WenyuChiou/awesome-agentic-ai-zh/pull/393)) |
| [walinejs/waline](https://github.com/walinejs/waline) · 3k★ | New feature: sort comment threads by popularity in this blog comment system ([#4035](https://github.com/walinejs/waline/pull/4035)) |
| [FinMind/FinMind](https://github.com/FinMind/FinMind) · 3k★ ⇄ F | Size candlestick-chart subplots evenly when all indicator panels are on, so they no longer squeeze together ([#491](https://github.com/FinMind/FinMind/pull/491)) |
| [twikoojs/twikoo](https://github.com/twikoojs/twikoo) · 2k★ | New feature: an opt-in API in this blog comment system that returns the site-wide comment count, off by default so site owners decide whether to show it ([#1281](https://github.com/twikoojs/twikoo/pull/1281)) |
| [yutto-dev/yutto](https://github.com/yutto-dev/yutto) · 2k★ | Fix video downloads in this Bilibili downloader where the unsigned video-info API returned HTTP 412, by switching to the WBI-signed endpoint the website uses ([#916](https://github.com/yutto-dev/yutto/pull/916)) |
| [commenthol/date-holidays](https://github.com/commenthol/date-holidays) · 1k★ | Bring Taiwan's public holidays in line with the official government calendars for 2017–2027: weekend substitute days, the Children's Day / Tomb Sweeping Day clash, and the holidays added by the 2025 act ([#734](https://github.com/commenthol/date-holidays/pull/734)) |
| [rsheftel/pandas_market_calendars](https://github.com/rsheftel/pandas_market_calendars) · 1k★ ⇄ F | New feature: Taiwan Futures Exchange (TAIFEX) calendars, with the after-hours session counted toward the next trading day ([#536](https://github.com/rsheftel/pandas_market_calendars/pull/536)) |
| [gerrymanoim/exchange_calendars](https://github.com/gerrymanoim/exchange_calendars) | Add 13 missing closures to the Taiwan Stock Exchange calendar (typhoons, Lunar New Year, 2027 holidays) and observe Constitution Day on the nearest weekday ([#654](https://github.com/gerrymanoim/exchange_calendars/pull/654), merged through [#728](https://github.com/gerrymanoim/exchange_calendars/pull/728)) |

</details>

<details>
<summary><b>S · Science line 科學線</b> · 12 stations, 16 merged PRs</summary>

| Station | What I did |
|---|---|
| [statsmodels/statsmodels](https://github.com/statsmodels/statsmodels) · 12k★ ⇄ F | New feature: preliminary ARMA estimation with the innovations algorithm, so `ARIMA.fit(method="innovations")` also works with AR terms; `innovations()` now honors `demean=False` ([#11229](https://github.com/statsmodels/statsmodels/pull/11229), [#11235](https://github.com/statsmodels/statsmodels/pull/11235)) |
| [subsurface/subsurface](https://github.com/subsurface/subsurface) · 3k★ | Report a failed cloud connection as a connection error in the dive log app, instead of telling the user their email or password is wrong ([#5158](https://github.com/subsurface/subsurface/pull/5158)) |
| [niklasf/python-chess](https://github.com/niklasf/python-chess) · 3k★ | Fix cancelling queued chess-engine commands, so a new analysis can start while the previous one is still stopping ([#1227](https://github.com/niklasf/python-chess/pull/1227)) |
| [c2g-dev/city2graph](https://github.com/c2g-dev/city2graph) · 2k★ | New feature: fill missing stop times between known times when building transit OD pairs and summary graphs from GTFS ([#309](https://github.com/c2g-dev/city2graph/pull/309)) |
| [optiland/optiland](https://github.com/optiland/optiland) · 1k★ | Read CODE V central obscurations correctly so lens files round-trip; stop Latin-1 Zemax files from importing some surfaces twice ([#1206](https://github.com/optiland/optiland/pull/1206), [#1214](https://github.com/optiland/optiland/pull/1214)) |
| [rism-digital/verovio](https://github.com/rism-digital/verovio) · 1k★ | Fix back-to-back repeat endings in the music-notation engine: expanding repeats for MIDI and timemap output crashed or played notes in the wrong order ([#4593](https://github.com/rism-digital/verovio/pull/4593)) |
| [jamovi/jamovi](https://github.com/jamovi/jamovi) | New feature: open and import Apache Parquet files in this statistical spreadsheet, keeping categories, dates and missing values ([#1919](https://github.com/jamovi/jamovi/pull/1919)) |
| [mdshw5/pyfaidx](https://github.com/mdshw5/pyfaidx) | FASTA long names with CRLF / comments, BGZF files over 64 KiB, and tests for editing CRLF files in place ([#255](https://github.com/mdshw5/pyfaidx/pull/255), [#256](https://github.com/mdshw5/pyfaidx/pull/256), [#257](https://github.com/mdshw5/pyfaidx/pull/257)) |
| [ros-tooling/generate_parameter_library](https://github.com/ros-tooling/generate_parameter_library) | New feature: a `type: enum` for ROS 2 parameters, generating C++ and Python enums with validation from the YAML schema ([#446](https://github.com/ros-tooling/generate_parameter_library/pull/446)) |
| [GalSim-developers/GalSim](https://github.com/GalSim-developers/GalSim) | Skip a redundant copy when the random-number generators fill NumPy arrays in place, used in astronomical image simulations ([#1381](https://github.com/GalSim-developers/GalSim/pull/1381)) |
| [Electrostatics/pdb2pqr](https://github.com/Electrostatics/pdb2pqr) | Give RNA's two 2' hydrogens the right CHARMM charges and radii when preparing molecules for electrostatics calculations; they had been swapped ([#523](https://github.com/Electrostatics/pdb2pqr/pull/523)) |
| [astropy/astropy-data](https://github.com/astropy/astropy-data) | Add the Lulin (Taiwan), Kiso and Nobeyama observatories, so Astropy's `EarthLocation.of_site()` can find them ([#176](https://github.com/astropy/astropy-data/pull/176)) |

</details>

<details>
<summary><b>D · Dev tools line 開發工具線</b> · 12 stations, 22 merged PRs</summary>

| Station | What I did |
|---|---|
| [bokeh/bokeh](https://github.com/bokeh/bokeh) · 21k★ ⇄ A | Fixed reST directives that silently hid sections of the docs; let `ColumnDataSource.patch()` accept NumPy integer indices; make `bokeh serve --show` open and print an `https://` URL when SSL is on, with IPv6 hosts in brackets ([#15795](https://github.com/bokeh/bokeh/pull/15795), [#15818](https://github.com/bokeh/bokeh/pull/15818), [#15819](https://github.com/bokeh/bokeh/pull/15819)) |
| [toss/es-toolkit](https://github.com/toss/es-toolkit) · 11k★ | Make `debounce` and `throttle` in the lodash-compatible layer handle options set to `undefined` the way lodash does, so call timing stays the same when a project switches from lodash ([#2229](https://github.com/toss/es-toolkit/pull/2229)) |
| [WenyuChiou/awesome-agentic-ai-zh](https://github.com/WenyuChiou/awesome-agentic-ai-zh) · 9k★ ⇄ T | Add the safety note that opens each category of the MCP / Skills catalog to the English and Simplified Chinese versions, where 15 of the 17 were missing ([#387](https://github.com/WenyuChiou/awesome-agentic-ai-zh/pull/387)); write the section on what to check before dispatching a subagent (tools, permission mode, turn limit), tested on real Claude Code runs, in all three languages ([#393](https://github.com/WenyuChiou/awesome-agentic-ai-zh/pull/393)) |
| [adbar/trafilatura](https://github.com/adbar/trafilatura) · 7k★ | Resolve relative links against the page URL and `<base href>`; new feature: extract tags and categories from more page sources (`rel` links, JSON-LD keywords, `article:tag`) ([#1170](https://github.com/adbar/trafilatura/pull/1170), [#1178](https://github.com/adbar/trafilatura/pull/1178)) |
| [analogjs/analog](https://github.com/analogjs/analog) · 3k★ | Stack overflow on large inline sourcemaps; i18n prerender routes; sitemap route filtering ([#2796](https://github.com/analogjs/analog/pull/2796), [#2807](https://github.com/analogjs/analog/pull/2807), [#2808](https://github.com/analogjs/analog/pull/2808)) |
| [pionxzh/chatgpt-exporter](https://github.com/pionxzh/chatgpt-exporter) · 3k★ | New features: prompt headings that turn Markdown exports into a navigable outline; Canvas documents and their edits in Markdown, HTML and Copy Text exports ([#422](https://github.com/pionxzh/chatgpt-exporter/pull/422), [#424](https://github.com/pionxzh/chatgpt-exporter/pull/424)) |
| [patoles/agent-flow](https://github.com/patoles/agent-flow) · 2k★ | Match parallel tool calls by tool-use id in the Claude Code / Codex visualizer ([#110](https://github.com/patoles/agent-flow/pull/110)) |
| [TA-Lib/ta-lib](https://github.com/TA-Lib/ta-lib) · 2k★ ⇄ F | Make ranged indicator calls on the npm package's WASM path copy only the bars they read: a last-bar ATR call over a million bars went from 589 µs to 0.4 µs ([#612](https://github.com/TA-Lib/ta-lib/pull/612)) |
| [boxed/mutmut](https://github.com/boxed/mutmut) · 2k★ | Stop the mutation-testing run from hanging forever at "Generating mutants" when a worker process dies (for example from running out of memory); it now fails with an error naming the file ([#645](https://github.com/boxed/mutmut/pull/645)) |
| [x18n-dev/x18n](https://github.com/x18n-dev/x18n) | Keep finding translation keys in Svelte components whose `<style>` block is SCSS; this i18n linter used to skip the whole component ([#169](https://github.com/x18n-dev/x18n/pull/169)) |
| [ember-cli/eslint-plugin-ember](https://github.com/ember-cli/eslint-plugin-ember) | Autofixes that produced broken templates or changed behavior ([#2895](https://github.com/ember-cli/eslint-plugin-ember/pull/2895), [#2897](https://github.com/ember-cli/eslint-plugin-ember/pull/2897), [#2898](https://github.com/ember-cli/eslint-plugin-ember/pull/2898), [#2899](https://github.com/ember-cli/eslint-plugin-ember/pull/2899)) |
| [cooklang/cooklang-rs](https://github.com/cooklang/cooklang-rs) | Read flat `source.*` keys in recipe metadata, so the recipe source and author show up whichever way a recipe writes them ([#160](https://github.com/cooklang/cooklang-rs/pull/160)) |

</details>

<details>
<summary><b>A · Apps line 應用線</b> · 13 stations, 19 merged PRs</summary>

| Station | What I did |
|---|---|
| [bevyengine/bevy](https://github.com/bevyengine/bevy) · 51k★ | Stop text inputs in this game engine from jumping up and down while typing when a line is taller than the input box ([#26742](https://github.com/bevyengine/bevy/pull/26742)). |
| [bokeh/bokeh](https://github.com/bokeh/bokeh) · 21k★ ⇄ D | Fixed reST directives that silently hid sections of the docs; let `ColumnDataSource.patch()` accept NumPy integer indices; make `bokeh serve --show` open and print an `https://` URL when SSL is on, with IPv6 hosts in brackets ([#15795](https://github.com/bokeh/bokeh/pull/15795), [#15818](https://github.com/bokeh/bokeh/pull/15818), [#15819](https://github.com/bokeh/bokeh/pull/15819)) |
| [chartist-js/chartist](https://github.com/chartist-js/chartist) · 13k★ | New feature: a `legend()` layer that follows the chart's series names and colors, with a small core change agreed with the author so layers can read every series without changing the axes ([#1544](https://github.com/chartist-js/chartist/pull/1544)); contributor docs on recording screenshots for a new example ([#1548](https://github.com/chartist-js/chartist/pull/1548)) and a longer timeout for API tests that timed out on CI ([#1549](https://github.com/chartist-js/chartist/pull/1549)) |
| [dreamhunter2333/cloudflare_temp_email](https://github.com/dreamhunter2333/cloudflare_temp_email) · 12k★ | New feature: split emails larger than the Cloudflare D1 row-size limit into chunks, so this self-hosted temporary-email service stores them instead of failing ([#1258](https://github.com/dreamhunter2333/cloudflare_temp_email/pull/1258)). |
| [Leantime/leantime](https://github.com/Leantime/leantime) · 12k★ | Make the Kanban board in this project-management app put tasks with no priority or effort in one lane, remember collapsed swimlanes after a reload, and show due-soon and overdue alerts correctly ([#4148](https://github.com/Leantime/leantime/pull/4148)) |
| [gridstack/gridstack.js](https://github.com/gridstack/gridstack.js) · 9k★ | Fix mirrored drop positions when dragging widgets into right-to-left dashboard grids ([#3471](https://github.com/gridstack/gridstack.js/pull/3471)) |
| [netalertx/NetAlertX](https://github.com/netalertx/NetAlertX) · 8k★ | Keep dropdown values that contain characters like `&` when a form option is selected, so device settings are no longer lost ([#1880](https://github.com/netalertx/NetAlertX/pull/1880)) |
| [getfider/fider](https://github.com/getfider/fider) · 5k★ | New feature: `plaintext` and `slack` template functions for this feedback platform's webhooks, so post titles and descriptions reach Slack and other JSON services without broken markup or escaping ([#1787](https://github.com/getfider/fider/pull/1787)) |
| [openseadragon/openseadragon](https://github.com/openseadragon/openseadragon) · 4k★ | New feature: `tileSourceOptions` in this zoomable-image viewer, to set options such as the IIIF image quality on tile sources opened from a URL, with a warning when they cannot apply ([#3041](https://github.com/openseadragon/openseadragon/pull/3041)) |
| [lklynet/aurral](https://github.com/lklynet/aurral) · 3k★ | New feature: the docked player panel resizes from its left edge by mouse or keyboard, like the sidebar; and a TV remote's play/pause, next and previous buttons now control the web player ([#2157](https://github.com/lklynet/aurral/pull/2157), [#2158](https://github.com/lklynet/aurral/pull/2158)) |
| [maplibre/maputnik](https://github.com/maplibre/maputnik) · 3k★ | New feature: the icon picker in this map-style editor shows a thumbnail next to each sprite name, so you can see an icon before choosing it ([#2359](https://github.com/maplibre/maputnik/pull/2359)) |
| [cooklang/cookcli](https://github.com/cooklang/cookcli) · 1k★ | Show the recipe source as a link in the web UI for both nested and flat `source` metadata; new feature: recipe notes as their own pages in cooking mode, with links that work there and on the recipe page ([#853](https://github.com/cooklang/cookcli/pull/853), [#855](https://github.com/cooklang/cookcli/pull/855)) |
| [freelawproject/courtlistener](https://github.com/freelawproject/courtlistener) · 1k★ | New feature: notification toasts on this court-records site now stack instead of closing each other, with a queue when the screen is full and keyboard and screen-reader support ([#8547](https://github.com/freelawproject/courtlistener/pull/8547)). |

</details>

#### Projects

- [yt-playlist-subs](https://github.com/jjohnnystwsss/yt-playlist-subs): turn a YouTube playlist into merged transcripts (manual/auto subtitles, Whisper fallback, members-only videos). Works as a CLI and a Claude skill.

<sub>The map is drawn by a script from my merged pull requests. Stations under construction are pull requests still in review.</sub>
