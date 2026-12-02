# Data Dictionary

Source: PNG schema docs in `dataset_information/`. Covers 510 rookie-cohort prospects across the 2023, 2024, and 2025 NFL drafts.

## players.csv — File 1
Demographic, collegiate, and draft metadata for the 510 rookie prospects.

| Column | Type | Description |
|---|---|---|
| nfl_id | int64 | Unique player identifier. Primary key across all tracking/performance tables. |
| display_name | str | Player's full legal name as registered with the NFL. |
| draft_year | int64 | Year the prospect entered the NFL Draft (2023, 2024, or 2025). |
| nfl_position | str | Official roster position (WR, CB, T, G, C, DT, DE, OLB, TE, SS, FS, NT, DB, ILB, MLB, RB, FB). |
| birth_date | str | Player date of birth, YYYY-MM-DD. |
| college_name | str | College/university played for prior to the draft. |
| college_conference | str | NCAA athletic conference of the collegiate team. |
| draft_round | int64/null | Round selected (1-7). null for UDFAs. |
| draft_pick_within_round | int64/null | Pick number within the specific draft round. null for UDFAs. |
| draft_overall_pick | int64/null | Overall pick number across the entire draft (1-259+). null for UDFAs. |

## combine_results.csv — File 2
Official anthropometric measurements, standardized physical testing splits, and Next Gen Stats draft grades from the NFL Scouting Combine.

| Column | Type | Description |
|---|---|---|
| draft_year | int64 | Year of the Scouting Combine (2023, 2024, 2025). |
| nfl_id | int64 | Unique player identifier matching players.csv. |
| combine_position | str | Position group the prospect participated with during Combine drills. |
| combine_height | float64 | Official prospect height in inches (e.g. 77.875 = 6'5.875"). |
| combine_weight | float64 | Official prospect body weight in pounds. |
| hand_size | float64 | Hand span measured from tip of thumb to tip of pinky, in inches. |
| arm_length | float64 | Arm length from acromion to tip of middle finger, in inches. |
| wing_span | float64 | Total fingertip-to-fingertip wingspan, in inches. |
| ten_yd_split | float64 | Official electronic 10-yard split time during the 40-yard dash (seconds). |
| forty | float64 | Official electronic 40-yard dash time (seconds). |
| vertical | float64 | Standing vertical jump height (inches). |
| broad_jump | float64 | Standing broad jump distance (inches). |
| three_cone | float64 | 3-cone (L-drill) agility time (seconds); null for drill opt-outs. |
| short_shuttle | float64 | 20-yard short shuttle (5-10-5) agility time (seconds); null for opt-outs. |
| bench_reps | float64 | Number of 225 lb bench press repetitions; null for opt-outs. |
| ngs_athleticism_score | int64 | Next Gen Stats composite athleticism score (0-100 percentile scale). |
| ngs_college_production_score | float64 | Next Gen Stats college production score based on college stats. |
| ngs_final_score | float64 | Next Gen Stats overall prospect score combining athleticism and college production. |

## combine_tracking.parquet — File 3
High-frequency optical tracking frames from NFL Scouting Combine drills (10 Hz, sampled every 0.10s).

| Column | Type | Description |
|---|---|---|
| draft_year | int64 | Year of Combine testing (2023, 2024, 2025). |
| event_id | str | Unique identifier linking all tracking frames within a single continuous drill attempt. |
| nfl_id | int64/null | Player identifier matching players.csv. For the ball entity, represents the nfl_id of the player in the given event_id. |
| entity_type | str | Entity tracked in the frame: PLAYER or BALL. |
| time | str | ISO 8601 timestamp for the optical tracking frame (sampled every 0.10s). |
| drill_type | str | Broad drill category (FORTY_YARD_DASH, THREE_CONE_DRILL, SHORT_SHUTTLE, SKILL_DRILLS_WR, SKILL_DRILLS_DB, SKILL_DRILLS_OL, SKILL_DRILLS_DL, SKILL_DRILLS_TE). |
| drill_name | str | Specific drill name (e.g. GAUNTLET_DRILL, RUN_THE_HOOP_DRILL, BACK_PEDAL_AND_TRANSITION_45_DEGREE_REACTION, SLOT_STRIKE_ROUTE_LEFT, PASS_PRO_MIRROR_DRILL). |
| attempt | int64 | Attempt number index for the prospect within the given drill. |
| x | float64 | Player horizontal position along field length in yards (0-120). |
| y | float64 | Player vertical position across field width in yards (0-53.33). |
| s | float64 | Instantaneous player speed in yards per second. |
| a | float64 | Instantaneous player acceleration in yards per second squared. |
| dis | float64 | Distance traveled from the previous tracking frame, in yards. |
| dir | float64 | Player motion direction angle in degrees (0-360). |

## player_career_successes.csv — File 4
Cumulative career volume statistics, snap counts, and accolades earned by the 510 prospects during rookie and subsequent seasons.

| Column | Type | Description |
|---|---|---|
| nfl_id | int64 | Unique player identifier matching players.csv. |
| career_offensive_snaps | int64 | Cumulative career offensive snaps (regular season + playoffs). |
| career_defensive_snaps | int64 | Cumulative career defensive snaps. |
| career_special_teams_snaps | int64 | Cumulative career special teams snaps. |
| career_games_active | int64 | Total regular-season games on the active roster. |
| career_games_started | int64 | Total regular-season games started. |
| ap_all_pro_1st_team | int64 | Total AP First-Team All-Pro selections. |
| ap_all_pro_2nd_team | int64 | Total AP Second-Team All-Pro selections. |
| pro_bowl_original_ballot | int64 | Total Pro Bowl selections on the original ballot (excluding alternate injury replacements). |

## player_play.csv — File 5
Granular in-game Next Gen Stats and play-by-play metrics for every snap involving the rookie cohort across 2023, 2024, 2025 seasons (N=316,338 player-play records).

### A. Play Context & Identifiers
| Column | Type | Description |
|---|---|---|
| game_id | int64 | Unique 10-digit game identifier matching games.csv. |
| play_id | int64 | Unique play identifier within the game. |
| team_abbr | str | 3-letter abbreviation of the team the player is on. |
| nfl_id | int64 | Unique player identifier matching players.csv. |
| lined_up_position | str | Position where the player aligned on this specific play. |
| play_description | str | Official textual play-by-play description. |
| quarter | int64 | Quarter of the game (1-4, or 5 for OT). |
| down | int64 | Current down (1-4). |
| yards_to_go | int64 | Yards needed for a first down or touchdown. |
| possession_team | str | 3-letter abbreviation of the offensive team. |
| yardline_side | str | 3-letter abbreviation of the team side of the field the ball is spotted on. |
| yardline_number | int64 | Distance in yards to the nearest goal line (1-50). |
| game_clock | str | Game clock remaining in the quarter, MM:SS. |
| pre_snap_home_score | int64 | Home team score prior to the snap. |
| pre_snap_visitor_score | int64 | Visiting team score prior to the snap. |
| play_direction | str | Direction of offensive play progression (left or right). |

### B. Win Probability & Expected Points
| Column | Type | Description |
|---|---|---|
| pre_snap_home_team_win_probability | float64 | Home team estimated win probability prior to snap. |
| pre_snap_visitor_team_win_probability | float64 | Visiting team estimated win probability prior to snap. |
| home_team_win_probability_added | float64 | Change in home team win probability produced by the play. |
| visitor_team_win_probility_added | float64 | Change in visiting team win probability produced by the play. |
| expected_points_added | float64 | Net Expected Points Added (EPA) generated on the play. |
| expected_points | float64 | Expected points value of the offensive drive state prior to snap. |

### C. Schemes, Formations & Play Results
| Column | Type | Description |
|---|---|---|
| offense_formation | str | Offensive pre-snap personnel formation (SHOTGUN, SINGLEBACK, EMPTY, I_FORM, PISTOL, JUMBO). |
| receiver_alignment | str | Wide receiver alignment distribution (e.g. 3x1, 2x2, 3x2, 1x1, 4x1). |
| pass_result | str | Outcome of the pass play: C (Complete), I (Incomplete), S (Sack), IN (Interception), R (Scramble). |
| pass_length | float64 | Air yards traveled by the pass past the line of scrimmage (negative for passes behind the LOS). |
| play_nullified_by_penalty | str | Y if the play outcome was wiped out by penalty, N otherwise. |
| penalty_yards | float64 | Total penalty yardage enforced on the play. |
| pre_penalty_yards_gained | int64 | Gross yards gained before penalty assessment. |
| yards_gained | int64 | Official net yards gained on the play. |
| team_coverage_man_zone | str | Primary defensive coverage scheme classification (MAN_COVERAGE, ZONE_COVERAGE). |
| team_coverage_type | str | Specific defensive coverage shell (COVER_1, COVER_2, COVER_3, COVER_4, COVER_6_ZONE, COVER_0, PREVENT). |
| in_motion_at_ball_snap | bool | True if the player was in active pre-snap motion when the ball was snapped. |

### D. Receiver & Ball Carrier Metrics
| Column | Type | Description |
|---|---|---|
| target | bool | True if the player was the intended target of the pass. |
| rec_yards | float64 | Receiving yards gained by the player on the play. |
| rush_yards | float64 | Rushing yards gained by the player on the play. |
| yards_after_catch | float64 | Yards gained by the receiver after securing the catch (YAC). |
| fumble | float64 | 1.0 if the player fumbled the ball on the play, 0.0 otherwise. |
| fumble_lost | float64 | 1.0 if the player's fumble was recovered by the opponent. |
| route_ran | str | Specific route run by the receiver (GO, OUT, SLANT, CROSS, POST, CORNER, HITCH, SCREEN, FLAT, WHEEL). |
| separation_at_pass_forward | float64 | Distance in yards to the nearest defender at the moment the ball is thrown. |
| cushion | float64 | Pre-snap distance in yards between the receiver and their primary coverage defender. |
| expected_yards_after_catch | float64 | Next Gen Stats expected yards after catch model prediction at catch moment. |

### E. Offensive Line & Pass Protection Metrics
| Column | Type | Description |
|---|---|---|
| dropback_duration | float64 | Time from snap to pass release, sack, or pressure (seconds). |
| extended_sack_allowed | float64 | Sacks allowed on extended dropbacks exceeding 4.0 seconds. |
| pass_rushers_encountered | float64 | Number of distinct pass rushers engaged by the offensive lineman on the play. |
| peak_pressure_probability_allowed | float64 | Peak estimated pressure probability allowed by the offensive lineman. |
| pressure_allowed | bool | True if the offensive lineman allowed a pressure (QB hurry, hit, or sack). |
| sack_allowed | float64 | Sacks charged to the offensive lineman (1.0 solo, 0.5 shared). |
| time_to_pressure_allowed | float64 | Time in seconds from snap until the offensive lineman allowed pressure. |

### F. Defensive Pass Rush & Tackle Metrics
| Column | Type | Description |
|---|---|---|
| blitzing | bool | True if the defender was rushing the passer on a blitz. |
| player_get_off | float64 | Time in seconds from ball snap until the defensive rusher moves forward across the LOS. |
| sack | float64 | 1.0 if the defender recorded a sack (0.5 for shared sack). |
| tackle | float64 | 1.0 if the defender made a solo tackle on the ball carrier. |
| assist | float64 | 1.0 if the defender assisted on a tackle. |
| caused_forced_fumble | float64 | 1.0 if the defender forced a fumble on the play. |
| recovered_fumble | float64 | 1.0 if the player recovered a loose fumble. |
| tackle_for_loss | float64 | 1.0 if the tackle stopped the play behind the line of scrimmage for negative yards. |
| time_to_pressure | float64 | Time elapsed from snap until this defender generated pressure on the QB. |
| time_to_qb_hurry | float64 | Time elapsed from snap until this defender forced a QB hurry. |
| coverage_assignment | str | Pre-snap coverage assignment (MAN, DEEP_THIRD, FLAT, HOOK_CURL, etc.). |
| coverage_assignment_at_snap | str | Coverage responsibility updated at ball snap following pre-snap motion. |
| quick_pressure | float64 | 1.0 if a pass rusher pressures within 2.50 seconds of the snap. |
| unblocked_pressure | float64 | 1.0 if a pass rusher pressured the QB through this lineman's gap without being blocked. |

## games.csv — File 6
Schedule, season, and team matchup metadata for all 1,002 NFL regular-season and playoff games across 2023, 2024, and 2025.

| Column | Type | Description |
|---|---|---|
| game_id | int64 | Unique 10-digit game identifier (YYYYMMDD##). Primary key. |
| game_key | int64 | Historical NFL game key identifier. |
| season | int64 | NFL season year (2023, 2024, 2025). |
| season_type | str | REG (Regular Season) or POST (Playoffs). |
| week | int64 | Week number within the season (Weeks 1-18). |
| home_team_abbr | str | 3-letter abbreviation of the home team. |
| visitor_team_abbr | str | 3-letter abbreviation of the visiting team. |

## game_tracking_2023.parquet / game_tracking_2024_part{1,2}.parquet / game_tracking_2025_part{1,2,3}.parquet — Files 7, 8, 9
10 Hz high-frequency in-game optical tracking frames for all rookie cohort prospects across each respective NFL season. (Split from the original single-season CSVs into parquet parts to stay under GitHub's 100MB file limit; parts are disjoint by game_id — concatenate for full-season data.)

| Column | Type | Description |
|---|---|---|
| game_id | int64 | Game identifier matching games.csv. |
| play_id | int64 | Play identifier matching player_play.csv. |
| nfl_id | int64 | Player identifier matching players.csv (tracks all 510 rookie cohort prospects). |
| time | str | ISO 8601 timestamp for the in-game optical tracking frame (sampled every 0.10s). |
| x | float64 | Player horizontal position along field length in yards (0-120). |
| y | float64 | Player vertical position across field width in yards (0-53.33). |
| s | float64 | Instantaneous player speed in yards per second. |
| a | float64 | Instantaneous player acceleration in yards per second squared. |
| dis | float64 | Distance traveled from the previous tracking frame, in yards. |
| o | float64 | Player body orientation angle in degrees (0-360). |
| dir | float64 | Player motion direction angle in degrees (0-360). |
| event | str/null | Game play milestone event tag (ball_snap, pass_forward, pass_arrived, tackle, touchdown, first_contact, out_of_bounds, etc.), or null for regular frames. |

## Field Coordinate System
Origin (0,0) at home endzone / home sideline corner. X increases toward visitor endzone (0-120 yards, with endzones 0-10 and 110-120). Y increases from home sideline (0) to visitor sideline (53.3 yards). `o` and `dir` angles increase clockwise from 0° (facing up the home endzone... see `dataset_information/field_coordinates.png` for the diagram).
