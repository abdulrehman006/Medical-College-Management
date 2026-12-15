# Medical College Manager — guide for AI agents working on this website

This WordPress site runs a custom plugin, **Medical College Manager** (plugin
folder `medical-college-manager`, text domain `medical-college-manager`,
version 1.32.0). It adds the college's content types, department pages,
listings, shortcodes and Elementor widgets. Read this guide before you create,
edit or lay out anything, so that you use what the plugin already provides
instead of building it again by hand.

Everything below was checked against the plugin's code and a running copy of
the site. Names in `code` are exact: use them character for character.

---

## 1. Rules — read these first

1. **Never edit the plugin's files, the theme's files, or the database
   directly.** Work through WordPress (REST API, wp-admin, Elementor). The
   theme is Hello Elementor; it must not be edited and no child theme is used.
2. **Do not hand-build what the plugin generates.** Lists of doctors, courses,
   events, notices, jobs and so on come from the content types below. To show
   them, place a plugin widget or shortcode; do not type the list into a page.
   Typed lists go out of date; plugin lists update themselves.
3. **Students are private.** The `mcm_student` type is not in the REST API,
   has no public pages and holds personal data. Never try to read, export,
   show or publish student details. A student list appears on the site only
   if an administrator has switched on Settings → Privacy → "Make student
   lists public", and even then only safe fields are shown.
4. **One record per person.** Consultants and Team members are identified by
   email. Before creating a person, search for an existing record with the
   same name or email and update that one instead (add the new department to
   it). Never create a second record for the same person.
5. **Departments, sessions, faculty and categories are taxonomy terms**, not
   text. Attach existing terms (by ID) rather than creating near-duplicates
   such as "Cardiology" and "Cardiology Dept". Create a new term only when it
   genuinely does not exist.
6. **Dates are stored as `YYYY-MM-DD` and times as `HH:MM` (24-hour).** Day-
   first input such as `15/10/2026` is understood; month-first US dates are
   not (`10/11/2026` means 10 November). An invalid date is refused, not stored.
7. **Never change URL slugs** of content types or taxonomies, and never rename
   a meta key. Pages, menus and links across the site depend on them.
8. **Do not deploy, delete in bulk, or change plugin settings** (College
   Manager → Settings, Header & Footer, Social Bar) unless the site owner
   asked for that specific change.
9. When you are unsure whether something exists, check (list the type or the
   terms) before creating it.

---

## 2. What you can and cannot do through the REST API

Most MCP connections to WordPress work through the REST API (`/wp-json/wp/v2/…`).
On this site:

| Task | Through REST? |
|---|---|
| Create / edit / publish entries of the 14 public content types (title, content, excerpt, status, featured image) | **Yes** — `/wp/v2/<type>` |
| Attach departments, categories, faculty etc. to an entry | **Yes** — send term IDs in the taxonomy field, e.g. `"mcm_department": [12, 15]` |
| Create / edit terms (departments, categories…) | **Yes** — `/wp/v2/<taxonomy>` |
| Department page fields (Head of Department, message, hero image…) | **Yes** — term `meta` (see §5) |
| The plugin's own fields on entries (designation, email, phone, event date, deadlines, fees…) | **No, not at present.** These post types do not declare "custom-fields" support, so WordPress leaves `meta` out of their REST responses and **silently ignores `meta` you send** (the request still returns 201). Do not assume a field was saved. |
| Students | **No** — not in the REST API at all (by design). |
| Elementor page layouts | **Not through core REST.** Layouts live in the protected post meta `_elementor_data`. Only possible if your MCP connection has Elementor-specific tools (see §8). |
| Plugin settings, header/footer, social bar | **No** — wp-admin only. |

**Consequences you must respect until the site owner enables field access:**

- If a task needs a field value (an event's date, a job's last date, a
  doctor's designation or email), you cannot set it over REST. Create or edit
  the entry's title/content/terms if useful, then **tell the user exactly
  which fields still need filling in wp-admin** (the field names are in §4).
- Over REST, a Consultant or Team member can be published without an email
  (the edit screen would refuse this). Do not publish people over REST; save
  them as `draft` and ask a human to add the email and publish, so the
  one-person-per-email rule (§1.4) is kept.
- An entry published without its date does not break anything, but it is
  flagged "Needs attention" in wp-admin and may sort or filter wrongly (an
  event with no date is neither "upcoming" nor "past").

The bulk alternative for fields is **College Manager → CSV Import / Export**
in wp-admin (a human uploads a CSV; sample files for every type are linked on
that screen). Matching rules: an `id` column updates that entry; people are
matched by email; otherwise rows create new entries.

---

## 3. Content types

All public types: REST base = the type key (e.g. `/wp/v2/mcm_event`), front-end
archive at `/<slug>/`, single entry at `/<slug>/<entry-slug>/`.

| Type key | Admin name | URL slug | "Supports" | Notes |
|---|---|---|---|---|
| `mcm_timetable` | Timetable | `/timetable/` | title | One row = one class slot. |
| `mcm_program` | Programs | `/programs/` | title, editor, thumbnail, excerpt | Each program automatically gets a matching `mcm_program_link` term (see §6). |
| `mcm_course` | Courses | `/courses/` | title, editor, thumbnail, excerpt | |
| `mcm_event` | Events | `/events/` | title, editor, thumbnail, excerpt | Upcoming / past is decided by the event date. |
| `mcm_consultant` | Consultants | `/consultants/` | title, editor, thumbnail | Title = the person's name. Classic editor. Email required and unique. |
| `mcm_team` | Team | `/team/` | title, editor, thumbnail | Faculty and staff. Title = name. Classic editor. Email required and unique. Grouped by Staff Type. |
| `mcm_admission` | Admissions | `/admissions/` | title, editor, thumbnail, excerpt | Open / upcoming / closed by its dates. |
| `mcm_notice` | Notices | `/notices/` | title, editor, thumbnail, excerpt | Announcements, results, circulars. Hidden after its expiry date. |
| `mcm_tender` | Tenders | `/tenders/` | title, editor, thumbnail, excerpt | Hidden from the front end after its submission deadline (still in wp-admin). |
| `mcm_scholarship` | Scholarships | `/scholarships/` | title, editor, thumbnail, excerpt | Open / closed by deadline. |
| `mcm_publication` | Publications | `/publications/` | title, editor, excerpt, thumbnail | Research papers; shown as Vancouver citations. |
| `mcm_research` | Research Projects | `/research/` | title, editor, excerpt, thumbnail | |
| `mcm_policy` | Policies | `/policies/` | title, editor, excerpt, thumbnail | Rules, SOPs, regulations (with PDF). |
| `mcm_job` | Jobs | `/jobs/` | title, editor, thumbnail, excerpt | Vacancies. Content = job description; featured image = the newspaper advert. |
| `mcm_student` | Students | none (private) | — | **Private. Not in REST. Do not touch.** |

The person's photo is the **featured image**. People without a photo get the
default male/female photo from settings (chosen by the private Gender field,
which is never shown or sent over REST).

---

## 4. Fields of each content type

Field type key: `text`, `textarea`, `number`, `date` (YYYY-MM-DD), `time`
(HH:MM), `email`, `url`, `media` (a URL — upload to the Media Library and use
its URL), `select` (only the listed values).

These are post meta keys (single value). They are edited in the meta boxes on
each entry's edit screen; see §2 for the REST limitation.

**Timetable `mcm_timetable`** — `mcm_day` select (Monday … Sunday) · `mcm_start_time` time · `mcm_end_time` time · `mcm_subject` text · `mcm_room` text · `mcm_year` text (Year / Semester)

**Program `mcm_program`** — `mcm_degree_level` · `mcm_duration` · `mcm_fees` · `mcm_intake` (all text) · `mcm_apply_url` url

**Course `mcm_course`** — `mcm_course_code` text · `mcm_credit_hours` number · `mcm_semester` text · `mcm_course_lead` text

**Event `mcm_event`** — `mcm_event_date` date · `mcm_start_time` time · `mcm_end_time` time · `mcm_venue` text · `mcm_organizer` text · `mcm_event_stream` url (live stream / embed) · `mcm_event_url` url (registration)

**Consultant `mcm_consultant`** — `mcm_designation` text · `mcm_qualifications` textarea · `mcm_experience` text · `mcm_joining_date` date · `mcm_gender` (Male / Female; private, never shown) · `mcm_opd_days` text · `mcm_opd_time` text · `mcm_phone` text (optional) · `mcm_email` email (**required, unique among consultants**) · `mcm_linkedin` · `mcm_orcid` · `mcm_scholar` · `mcm_pubmed` (urls; ORCID / Google Scholar / PubMed show as buttons on the profile)

**Team `mcm_team`** — same as Consultant except no OPD fields: `mcm_designation` · `mcm_qualifications` · `mcm_experience` · `mcm_joining_date` · `mcm_gender` · `mcm_phone` · `mcm_email` (**required, unique among team**) · `mcm_linkedin` · `mcm_orcid` · `mcm_scholar` · `mcm_pubmed`.
A doctor may be both a Consultant and a Team member (two types, two records).

**Admission `mcm_admission`** — `mcm_program_name` text · `mcm_open_date` date · `mcm_close_date` date · `mcm_eligibility` textarea · `mcm_fee` text · `mcm_apply_url` url

**Notice `mcm_notice`** — `mcm_notice_priority` select (Normal / Important / Urgent) · `mcm_notice_pinned` select (No / Yes) · `mcm_notice_date` date (defaults to the publish date) · `mcm_notice_expiry` date (hidden after this) · `mcm_notice_url` url (if set, the notice links there, opening in a new tab) · `mcm_notice_attachment` media

**Tender `mcm_tender`** — `mcm_tender_institute` text · `mcm_tender_ref` text · `mcm_tender_open` date (published) · `mcm_tender_close` date (submission deadline; hidden after) · `mcm_tender_bid` date (bid opening) · `mcm_tender_fee` text · `mcm_tender_earnest` text · `mcm_tender_eligibility` textarea · `mcm_tender_doc` media · `mcm_tender_apply` url · `mcm_tender_on_board` select (Yes / No — show on the notice board)

**Scholarship `mcm_scholarship`** — `mcm_scholarship_amount` text · `mcm_scholarship_eligibility` textarea · `mcm_scholarship_deadline` date · `mcm_scholarship_apply` url · `mcm_scholarship_doc` media

**Publication `mcm_publication`** — `mcm_pub_authors` textarea (Vancouver order, comma separated) · `mcm_pub_journal` · `mcm_pub_year` · `mcm_pub_volume` · `mcm_pub_issue` · `mcm_pub_pages` (text) · `mcm_pub_type` select (Original Article, Review, Systematic Review, Meta-Analysis, Case Report, Editorial, Letter, Book Chapter, Conference Abstract) · `mcm_pub_doi` text (identifier only, e.g. `10.1234/abcd` — the link is built automatically) · `mcm_pub_pmid` text (number only) · `mcm_pub_url` url · `mcm_pub_pdf` media · `mcm_pub_supervisor` text · `mcm_pub_fellows` textarea · `mcm_pub_open_access` select (No / Yes) · `mcm_pub_impact` text · `mcm_pub_indexing` text

**Research project `mcm_research`** — `mcm_res_pi` text (supervisor / PI) · `mcm_res_status` select (In Progress / Completed / Dropped) · `mcm_res_start` date · `mcm_res_completed` date · `mcm_res_students` textarea · `mcm_res_coinv` textarea · `mcm_res_funding` text · `mcm_res_doc` media

**Policy `mcm_policy`** — `mcm_policy_issuer` text · `mcm_policy_ref` text · `mcm_policy_date` date · `mcm_policy_doc` media

**Job `mcm_job`** — `mcm_job_publish_date` date (a future date hides the job everywhere until then) · `mcm_job_deadline` date · `mcm_job_deadline_time` time · `mcm_job_extended_deadline` date · `mcm_job_apply_url` url · `mcm_job_apply_label` text · `mcm_job_how_to_apply` textarea · `mcm_job_document` media · `mcm_job_voucher` media · `mcm_job_posts` number · `mcm_job_scale` text · `mcm_job_type` select (Regular, Contract, Ad-hoc, Visiting, Internship) · `mcm_job_contact` text · `mcm_job_on_board` select (Yes / No).
`mcm_job_effective_deadline` is computed by the plugin (read-only; never write it).

---

## 5. Taxonomies (shared terms that connect everything)

REST base = the taxonomy key (e.g. `/wp/v2/mcm_department`). Front-end term
page at `/<slug>/<term-slug>/`.

| Taxonomy | Name | URL slug | Used by | Hierarchical |
|---|---|---|---|---|
| `mcm_department` | Department | `/department/` | all 15 content types | yes |
| `mcm_session` | Session | `/session/` | Timetable, Course, Admission, Student | yes |
| `mcm_teacher` | Faculty (one term = one person) | `/faculty/` | Timetable, Course, Consultant, Team, Publication, Research | no |
| `mcm_specialty` | Specialty | `/specialty/` | Consultant, Team | no |
| `mcm_research_area` | Research Area | `/research-area/` | Publication, Research, Consultant, Team | yes |
| `mcm_staff_type` | Staff Type | `/staff-type/` | Team | yes |
| `mcm_program_link` | Program (connector) | `/program/` | Course, Timetable, Admission, Student | yes |
| `mcm_program_cat` | Program Category | `/program-category/` | Program | yes |
| `mcm_course_cat` | Course Category | `/course-category/` | Course | yes |
| `mcm_event_cat` | Event Category | `/event-category/` | Event | yes |
| `mcm_notice_cat` | Notice Category | `/notice-category/` | Notice | yes |
| `mcm_tender_cat` | Tender Category | `/tender-category/` | Tender | yes |
| `mcm_scholarship_cat` | Scholarship Type | `/scholarship-type/` | Scholarship | yes |
| `mcm_policy_cat` | Policy Category | `/policy-category/` | Policy | yes |
| `mcm_job_cat` | Job Category | `/job-category/` | Job | yes |
| `mcm_level` | Level (Graduate / Undergraduate) | private | Student | yes |

Staff Type terms are seeded once: "Teaching & Technical Staff"
(`teaching-technical-staff`) and "Support Staff" (`support-staff`).

**Department fields (term meta, editable over REST):**

| Key | Meaning |
|---|---|
| `mcm_term_video` | Hero video URL (YouTube / Vimeo) — wins over the image |
| `mcm_term_banner` | Hero image URL |
| `mcm_term_hod` | Head of Department's name |
| `mcm_term_hod_photo` | HOD photograph URL |
| `mcm_term_message` | Head of Department's message (plain text, line breaks kept) |
| `mcm_term_email` | Departmental email |
| `mcm_term_phone` | Departmental phone |
| `mcm_term_hidden` | Sections to hide on the department page: comma-separated post type keys, e.g. `mcm_timetable,mcm_policy` |

Example: `POST /wp/v2/mcm_department/12` with
`{"meta": {"mcm_term_hod": "Prof. Dr. A. Khan", "mcm_term_message": "Welcome…"}}`.

---

## 6. How the content connects

Relationships are made **only by sharing terms** — there are no "related post"
fields to fill in.

- **Department** is the backbone. Tag an entry with a department and it
  appears on that department's page and in every listing filtered by it.
- **Faculty (`mcm_teacher`)** = one person. Tag the person's Consultant/Team
  record, their Timetable slots, Courses, Publications and Research with the
  same Faculty term, and their profile page lists their teaching and papers.
- **Program connector (`mcm_program_link`)**: creating a Program entry
  automatically creates a matching Program term. Tag Courses, Timetable and
  Admissions with that term and the program's page lists its curriculum,
  schedule and intake. Do not create Program terms by hand.
- **Research Area** links publications and research projects to the people
  who work in that area.
- The **Related Content** box on every edit screen (wp-admin) shows what an
  entry is connected to.

---

## 7. Front-end pages: archives, department pages, single pages

- **Archives** (`/consultants/`, `/events/`, `/publications/` …) and **term
  pages** (`/department/anatomy/`, `/faculty/<name>/` …) are rendered by the
  plugin's own template (`templates/archive-mcm.php`): a filter sidebar (search
  + checkboxes) next to the results, AJAX filtering, pagination. Timetable
  shows a table, people show profile cards, other types show info cards.
  You do not need to build these pages; just link to their URLs (e.g. in
  menus). They step aside only if a theme ships a specific template or the
  owner switched "archive filters" off in settings.
- **Department page** (`/department/<slug>/`): hero (video or image), Head of
  Department message card, then one titled section per content type that the
  department actually has (faculty, courses, timetable, events, publications,
  vacancies while it has open jobs, …). Empty sections are left out
  automatically; sections listed in `mcm_term_hidden` are hidden.
- **Single pages** (`/events/<slug>/` etc.): the theme shows the title and
  content; the plugin appends a details panel (dates, venue, fees, buttons,
  documents, the person's department/faculty links, publications…). So write
  only the description in the content — never retype the field values into
  the content.
- Each archive can have a title banner (video or image) set in College
  Manager → Settings.

**Automatic visibility rules** (do not "fix" these by editing dates or
deleting entries):

| Type | Rule |
|---|---|
| Notice | Hidden after `mcm_notice_expiry`. Sorted pinned → priority → date. "New" badge for 7 days. |
| Tender | Hidden from the front end after `mcm_tender_close`. |
| Job | Hidden before `mcm_job_publish_date`. Status Open / Closing soon (last 3 days by default) / Extended / Closed, in the site's timezone. Closed jobs leave lists but their page stays online. |
| Event | Upcoming / Past by `mcm_event_date`. |
| Admission | Upcoming / Open / Closed by open and close dates. |
| Scholarship | Open / Closed by `mcm_scholarship_deadline`. |

The Tenders, Scholarships, Notices, Admissions and Events lists in wp-admin
have a "Status on website" column, and
entries missing something the site relies on (e.g. a team member with no
department, an event with no date) are labelled "Needs attention".

---

## 8. Elementor widgets

The plugin adds a widget category **"Medical College"** in Elementor (free
version; Elementor Pro is not used). Prefer these widgets over hand-built
sections whenever the page shows college content.

### 8.1 Widget list

| `widgetType` (exact) | Panel name | Shows |
|---|---|---|
| `mcm_consultants` | Consultants | `mcm_consultant` listing |
| `mcm_team` | Team | `mcm_team` listing |
| `mcm_programs` | Programs | `mcm_program` listing |
| `mcm_courses` | Courses | `mcm_course` listing |
| `mcm_events` | Events | `mcm_event` listing |
| `mcm_timetable` | Timetable | `mcm_timetable` (table by default) |
| `mcm_admissions` | Admissions | `mcm_admission` listing |
| `mcm_tenders` | Tenders | `mcm_tender` listing |
| `mcm_scholarships` | Scholarships | `mcm_scholarship` listing |
| `mcm_research` | Research Projects | `mcm_research` listing |
| `mcm_policies` | Policies | `mcm_policy` listing |
| `mcm_jobs` | Jobs / Vacancies | `mcm_job` listing (open jobs by default) |
| `mcm_publications` | Publications | `mcm_publication` (citations or cards) |
| `mcm_blog` | Blog Posts | normal WordPress posts |
| `mcm_notice_ticker` | Notice Ticker | horizontal scrolling headline strip |
| `mcm_notice_board` | Notice Board | vertical auto-scrolling panel |
| `mcm_notices` | Notices List | static list of notices |
| `mcm_testimonial` | Testimonial / Message | e.g. "Message from the Principal" — photo, message, name |
| `mcm_contact_info` | Contact Info | rows of icon + label + value (phone, email, address…) |
| `mcm_slider` | Slider (Images & Videos) | image / YouTube / Vimeo / MP4 slides with text and buttons |

Every widget has a full **Style** tab (colours, typography, spacing, borders,
hover states) scoped to that widget only. Adjust looks there, not with custom
CSS on the page.

### 8.2 How to place them

- **In the Elementor editor** (human or an agent with editor/browser tools):
  search the widget panel for the name above and drag it in. All terms,
  items and options are chosen from dropdowns.
- **Through `_elementor_data`** (only if your MCP connection offers Elementor
  tools that read/write a page's Elementor JSON): a widget is an element like

  ```json
  {
    "id": "a1b2c3d",
    "elType": "widget",
    "widgetType": "mcm_consultants",
    "settings": {
      "view": "grid",
      "columns": "4",
      "count": 12,
      "filters": "yes",
      "tax_mcm_department": ["cardiology"]
    },
    "elements": []
  }
  ```

  placed inside a container's `elements` array. Use a new random 7-character
  hex `id` per element. Omitted settings use the defaults. After changing the
  JSON, Elementor's generated CSS for that page must be regenerated
  (Elementor → Tools → Regenerate CSS & Data), otherwise style settings do
  not show. Never rewrite the whole page JSON when adding one widget — insert
  the element and keep everything else unchanged.
- **If you cannot edit Elementor data**, use the matching shortcode (§9)
  inside Elementor's free "Shortcode" widget, or in a normal (non-Elementor)
  page's content.

### 8.3 Settings of the 13 listing widgets (Consultants … Publications)

Content section:

| Key | Values | Default |
|---|---|---|
| `view` | `grid`, `list`, `table`, `directory` (left filter sidebar), `citation` (publications) | `grid` (Timetable: `table`) |
| `columns` (responsive: `columns_tablet`, `columns_mobile`) | `"1"`–`"6"` | `"3"` |
| `count` | number of items | `12` |
| `status` | events: `upcoming`/`past`; admissions: `open`/`upcoming`/`closed`; scholarships, tenders: `open`/`closed`; jobs: `open`/`closed`/`all`; `""` = all | `""` (jobs: open) |
| `orderby` | `date`, `title`, `menu_order`, `rand`, `modified`, `post__in`, `field` | `date` |
| `order_field` | a field key of that type (when `orderby` = `field`), e.g. `mcm_event_date` | first field |
| `order` | `ASC`, `DESC` | `DESC` |
| `offset` | skip the first N | `0` |
| `paginate` | `yes` / `""` | `""` |
| `empty` | text when nothing is found | — |

Filters & Tools: `filters` (yes, default yes) · `search_box` (yes) · `placeholder` · `facets` (array of taxonomy keys to offer, e.g. `["mcm_department","mcm_specialty"]`; empty = all) · `sort_control` (yes) · `reset` (yes) · `search` (starting keyword) · `print` (yes/"") · `print_title`.

Include / Exclude: `tax_<taxonomy>` = array of **term slugs** to limit to (e.g. `tax_mcm_department: ["anatomy"]`); `ex_<taxonomy>` = term slugs to leave out; `ids` = array of post IDs to show only; `exclude_ids` = post IDs to leave out.

Display: `images` (`all` = uploaded or default photo, `uploaded`, `none`) · `image_size` · `table_cols` (array of column keys, e.g. `["title","mcm_designation","mcm_department"]`) · switches `show_specialty`, `show_designation`, `show_qualifications`, `show_department` (people) · `show_status`, `show_meta`, `show_excerpt` · `show_button` — each `yes` or `""` (default `yes`).

### 8.4 Notice widgets (`mcm_notice_ticker`, `mcm_notice_board`, `mcm_notices`)

`count` (1–50, default 10) · `category` (array of `mcm_notice_cat` slugs) ·
`priority` (`""`, `Urgent`, `Important`, `Normal`) · `include` (array of
`notice`, `job`, `tender`; empty = Settings → Notice board sources, by default
notices + open jobs + open tenders) · `department` (one department slug) ·
`days` (only the last N days; 0 = all current) · `show_badge` (yes).
Board and List also: `show_date` (yes). Ticker: `label` (default "Latest"),
`speed` 1–10. Board: `title` (default "Notice Board"), `height` px (per
device; default 340), `speed` 1–10, `more` ("View all notices" link, yes).
Category and priority filter notices only; jobs and tenders pass through.
An empty ticker or board shows nothing to visitors (logged-in editors see a
short note).

### 8.5 Other widgets — main content keys

- **Blog Posts `mcm_blog`**: `layout` (`list`/`grid`), `columns`, `intro`, `count`, `orderby`, `order`, `show_thumb`, `show_date`, `excerpt` (words; 0 hides), `show_more`, `read_more`, `empty`, `category`, `exclude_category`, `tag`, `author`, `offset`.
- **Testimonial / Message `mcm_testimonial`**: `title`, `title_tag`, `message` (rich text), `quote` (quotation mark), `image` (`{"url": "...", "id": 123}`), `name`, `designation`, `organization`, `link`, `image_position` (`left`/`right`/`top`, per device), `image_valign`, `image_width`, `gap`.
- **Contact Info `mcm_contact_info`**: `title`, `title_tag`, `subtitle`, `layout` (`row` = label left / value right, or `stacked`), `show_icons`, `show_labels`, `divider`, and `items` (repeater; each item: `icon`, `label`, `value`, `link_type` = `none`/`tel`/`mailto`/`whatsapp`/`map`/`url`, `link`, `link_target`).
- **Slider `mcm_slider`**: `slides` (repeater; each slide: `type` `image`/`video`, `image`, `video_source` `youtube`/`vimeo`/`hosted`, `video_url`, `video_file`, `video_play` `background`/`click`, `video_thumb`, `heading`, `description`, `button_text`, `link`, per-slide overlay/position/colour). Layout: `height_mode` (`custom`/`screen`/`ratio`), `height`, `ratio`, `stretch`, `per_view`, `gap`. Motion: `effect` (`slide`/`fade`), `speed`, `autoplay`, `delay`, `pause_hover`, `loop`, `navigation` (`both`/`arrows`/`dots`/`none`), `pagination` (`bullets`/`fraction`/`progress`), `link_click` (`button`/`slide`), `lightbox`, `kenburns`. Use it instead of hand-built carousels.

---

## 9. Shortcodes

Use these in Elementor's "Shortcode" widget or in normal page content. They
use the same renderer as the widgets.

### 9.1 Listings

`[mcm_consultants]` `[mcm_team]` (alias `[mcm_teams]`) `[mcm_programs]`
`[mcm_courses]` `[mcm_events]` `[mcm_timetable]` `[mcm_admissions]`
`[mcm_tenders]` `[mcm_scholarships]` `[mcm_publications]` `[mcm_research]`
`[mcm_policies]` `[mcm_jobs]` (alias `[mcm_vacancies]`) `[mcm_students]`
(private unless the owner enabled public students — do not add it).

Generic: `[mcm_grid type="mcm_event"]`, `[mcm_list type="…"]`,
`[mcm_table type="…"]`, `[mcm_single id="123"]` (one public entry).

Attributes (all optional):

| Attribute | Values |
|---|---|
| `view` | `grid`, `list`, `table`, `directory`, `citation` |
| `columns` | 1–6 (grid) |
| `count` | items per list / page (default 12) |
| `filters` | `yes` / `no` (default `no` for shortcodes) — AJAX search + dropdowns |
| `facets` | taxonomy keys to offer as filters, comma separated (e.g. `mcm_department,mcm_specialty`) |
| `search_box`, `reset`, `sort_control` | `yes` / `no` |
| `sort` | `newest` / `az` — starting order |
| `search`, `placeholder` | text |
| `category` | slug(s) of the type's primary taxonomy |
| `department`, `session`, `teacher` (alias `professor`), `specialty`, `level`, `research_area`, `program`, `staff_type` | term slug(s), comma separated |
| `status` | as in §8.3 |
| `orderby` | `date`, `title`, `menu_order`, `rand`, `modified`, `post__in`, `meta_value`, `field` |
| `order` | `ASC` / `DESC` |
| `meta_key`, `meta_type` | with `orderby="meta_value"` or `field` (e.g. `mcm_event_date`, `DATE`) |
| `ids`, `exclude_ids` | post IDs, comma separated |
| `offset` | skip N |
| `paginate` | `yes` / `no` |
| `print`, `print_title` | Print button (types enabled in settings) |
| `images` | `all`, `uploaded`, `none` |
| `table_cols` | e.g. `title,mcm_designation,mcm_department` |
| `show_button`, `show_specialty`, `show_designation`, `show_qualifications`, `show_department`, `show_excerpt`, `show_meta`, `show_status` | `yes` / `no` |
| `empty` | message when nothing is found |
| `class_css` | extra CSS class on the wrapper |

Examples:

```
[mcm_consultants view="directory" columns="3" filters="yes"]
[mcm_consultants department="cardiology" specialty="neonatology"]
[mcm_team staff_type="support-staff" view="grid" columns="4"]
[mcm_timetable view="table" filters="yes" print="yes" print_title="Class Timetable — Fall 2026"]
[mcm_events status="upcoming" count="6"]
[mcm_jobs status="open" department="anatomy"]
[mcm_publications professor="dr-sara-khan" view="citation"]
```

### 9.2 Notices

`[mcm_notice_ticker]` `[mcm_notice_board]` `[mcm_notices]` — attributes as in
§8.4: `count`, `category`, `department`, `priority`, `days`, `include`
(`notice,job,tender`), `speed`, `height`, `label`, `title`, `show_date`,
`show_badge`, `more`.

### 9.3 Department pages

`[mcm_department_hero department="anatomy"]` (hero video/image) ·
`[mcm_department_message department="anatomy"]` (HOD message card) ·
`[mcm_department_intro department="anatomy"]` (both) ·
`[mcm_department_sections department="anatomy"]` (every populated content
section). Without `department`, they use the department page they are on.

### 9.4 Other

- `[mcm_blog count="6" category="news" layout="grid" columns="3"]` — blog posts (attributes as the Blog widget).
- `[mcm_social_bar]` — the floating social links bar (only needed if "Show on whole website" is off in College Manager → Social Bar).

---

## 10. Site-wide pieces managed in wp-admin (do not change without being asked)

- **College Manager → Settings** (option `mcm_settings`): colours, card style,
  columns, default photos, letterhead for printing, which types print, archive
  banners, notice board sources, "Closing soon" days, public students, custom CSS.
- **College Manager → Header & Footer** (option `mcm_site_chrome`): the
  college header and footer that replace the theme's. Menus come from
  Appearance → Menus, locations `mcm-college-nav` (main menu),
  `mcm-college-quick` (top bar), `mcm-college-links-a` and
  `mcm-college-links-b` (footer columns 2 and 3), `mcm-college-legal` (footer
  bottom bar). To add a page to the main menu, edit the menu assigned to
  `mcm-college-nav`.
- **College Manager → Social Bar** (option `mcm_social`).
- **College Manager → CSV Import / Export**: bulk add/update of any type.
- **Users → Edit user → departments**: an administrator can limit an Editor
  or Author to certain departments. Such a user can only edit entries in
  those departments and cannot create departments. If your own account is
  limited this way, edits outside its departments will be refused — that is
  intended.

---

## 11. Common tasks — what to do

| Task | Do this |
|---|---|
| Add a news item / announcement | Create an `mcm_notice` (title, content, `mcm_notice_cat`, department). Priority, pin and expiry are fields (§2). It appears on the ticker, board and `/notices/` automatically. |
| Add an event | Create an `mcm_event` with department and `mcm_event_cat`; the date, time and venue are fields (§2). |
| Post a vacancy | Create an `mcm_job` (description in content, advert as featured image, `mcm_job_cat`, department); dates and apply link are fields (§2). |
| Add a doctor / staff member | First search existing `mcm_consultant` / `mcm_team` by name. If found, add the department to that record. If new, create it as a **draft** with name, photo, department, specialty, faculty, then ask a human to add the email and publish (§2). |
| Update a department page | Edit the `mcm_department` term's meta (§5) and description. Its sections fill themselves from tagged content. |
| Show doctors of one department on a page | Consultants widget with `tax_mcm_department`, or `[mcm_consultants department="<slug>"]`. |
| Make a page listing upcoming events | Events widget with `status` = `upcoming`, or `[mcm_events status="upcoming"]`. |
| Homepage notice strip under the header | Notice Ticker widget or `[mcm_notice_ticker]`. |
| A "Message from the Principal" block | Testimonial / Message widget. |
| Contact block (phone, email, address) | Contact Info widget. |
| Image/video banner carousel | Slider (Images & Videos) widget. |
| Link to all consultants / a department | Use the URLs `/consultants/`, `/department/<slug>/` — the pages already exist. |

When something needs a field you cannot set over REST, finish what you can
and list for the user, per entry, the exact field names (§4) still to fill.
