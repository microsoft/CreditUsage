<div align="center">

<br>

# Credit Usage & Chargebacks

### Monitor how Copilot credits are consumed, attribute usage to departments and surface capacity risk across your organization.

<br>

All reports and guides can be found on the [Analytics Hub](https://microsoft.github.io/Analytics-Hub/).

**Start here: [Connect your Viva Insights Consumption query](#direct-query-variant).** This is the recommended setup when your tenant has access: no recurring CSV handling, with source-query auto-refresh and Power BI scheduled refresh. Need the manual alternative or synthetic demo? Use [CSV Import](#csv-import-variant).

<br>

**Found this useful? ⭐ Star this repo to help others discover it!**

<br>

**[Dashboard Preview ↓](#dashboard-preview)** &nbsp;·&nbsp; **[Video Walkthrough ↓](#video-walkthrough)** &nbsp;·&nbsp; **[Instructions ↓](#instructions)** &nbsp;·&nbsp; **[Related Resources ↓](#related-resources)** &nbsp;·&nbsp; **[Email your Admin ↓](#email-your-admin)** &nbsp;·&nbsp; **[Live Web Apps ↗](https://microsoft.github.io/Analytics-Hub/cowork-billing/)**

<br>

</div>

---

<a id="dashboard-preview"></a>

<details open>
  <summary>▶️ <b>Credit Usage & Chargebacks Dashboard Preview</b></summary>

  <br>

  <img src="images/dashboard-preview.gif" alt="Credit Usage & Chargebacks Dashboard Preview" width="100%" />

</details>

The existing preview and video illustrate the earlier report layout. The Viva-connected template now has the redesigned eight-page layout described in the setup guide; the CSV template and synthetic demo are unchanged.

---

<a id="video-walkthrough"></a>

## 🎬 Video Walkthrough

**A guided tour of the report** — consumption, chargeback, Cowork prepaid allocation, optimization, and forecast. *(2m 15s)*

[![Watch the Cowork Chargeback walkthrough on YouTube](https://img.youtube.com/vi/msDBEUbtGlw/maxresdefault.jpg)](https://youtu.be/msDBEUbtGlw)

**▶ [Watch on YouTube](https://youtu.be/msDBEUbtGlw)**

---

<details open>
<summary><strong>📊 Why Monitor Credit Usage & Insights You Can Explore</strong></summary>

<br>

Copilot credits are a finite, paid resource. Tracking how they are consumed turns a flat invoice into an accountable, department-level picture. Monitoring credit usage helps you:
- Attribute consumption to the right departments and cost centers
- Spot the heaviest credit consumers and usage-intensity cohorts
- Recognize standout individuals and understand usage cohorts
- Compare consumption across teams to inform credit planning

<br>

**Consumption profile:**
How many credits is the organization consuming? How does usage break down by group, by sessions, and by usage intensity per user?

**Department attribution:**
Which departments and cost centers are driving consumption? How do credits roll up for chargeback at $0.01 per credit?

**Usage intensity:**
Which teams and people consume the most, and how does consumption concentrate across usage-intensity cohorts?

**Cohorts & standouts:**
Which usage cohort does each user fall into? Who are the standout individuals — high relative to their department average — worth recognizing or investigating?

</details>

---

<a id="instructions"></a>

<details open>
<summary><strong style="font-size:1.5em;">📋 Instructions</strong></summary>

<br>

<details open>
<summary><strong>Written Setup Guide</strong></summary>

<br>

### Choose your setup path

**Recommended: start with Viva Insights.** Create a saved custom Consumption query and connect the **Viva-connected** template (filename **Direct Query**) to its results. This avoids recurring manual exports. It requires Insights Analyst access to the relevant partition and consumption data; use the **CSV Import alternative** if that access is unavailable or you need the synthetic demo.

| Variant | Use it when | Data source | Refresh model | Template |
|---------|-------------|-------------|---------------|----------|
| **1. Viva-connected (recommended; file named Direct Query)** | You have Viva query access and want scheduled refresh without file handling | Saved Viva Insights Advanced Insights Consumption query | Import mode, with query auto-refresh and Power BI scheduled refresh | `Cowork Chargeback - Direct Query.pbit` |
| **2. CSV Import alternative** | You need a manual MAC export workflow or want to test the synthetic demo | Two CSV exports: Copilot credit consumption and Microsoft Entra org directory | Manual refresh after re-exporting files | `Cowork Chargeback - CSV.pbit` |

<a id="direct-query-variant"></a>

<details open>
<summary><strong>1. Recommended: Viva-connected setup (Direct Query filename)</strong></summary>

<br>

Use this walkthrough from the beginning, even if you have not created a Viva query before. You will create one saved **Consumption query**, copy two identifiers, open the template, and configure both refresh schedules. No CSV or separate Entra export is needed on this path.

> **The filename is not the Power BI connection mode.** The file is called `Cowork Chargeback - Direct Query.pbit`, but its tables use **Import** mode through the Viva Insights connector. It reads the latest completed query results when refreshed; it is not a real-time feed. Microsoft no longer supports the connector's **DirectQuery** mode. If a connector dialog asks for a mode, choose **Import**, **Pivoted**, and **Row-level data**. Do not switch the model to DirectQuery. [Microsoft connector guidance](https://learn.microsoft.com/en-us/viva/insights/advanced/analyst/power-bi-connector).

#### 1. Check access before opening Power BI

- Sign in to the [Viva Insights analyst portal](https://analysis.insights.cloud.microsoft/) with the work account that will create the query. It needs the **Insights Analyst** role and access to the intended partition and consumption data. Microsoft 365 Reports Reader access alone is not the Viva analyst role.
- If **Create analysis** or **Consumption query** is unavailable, ask your Viva Insights administrator to check role, partition access, licensing and feature availability. Do not substitute a Person query.
- Use a current **Power BI Desktop** release. To publish, you also need permission to the target workspace and the appropriate Power BI license. Keep the report limited to authorized viewers.

#### 2. Create the custom Consumption query

1. In the analyst portal's left navigation, click **Create analysis**.
2. Click **Create custom query**, then **Consumption query**. This is not a standard **Person query** and not the Consumption Dashboard's export/download button.
3. Under **Query setup**, enter a recognizable name, for example `Cowork_Chargeback_Daily`.
4. Set **Time period** to the period you need to analyze. For a first check, choose a recent period with known consumption; for ongoing reporting use a rolling period that covers your required history. A fixed custom date range does not move forward just because refresh is enabled.
5. Turn **Auto-Refresh** **On** so new completed source data can update the saved results.
6. Under the **Description** box, click **More Settings**. Set **Group by** to **Day** for this walkthrough. The default is Week, so change it explicitly. Daily data avoids spreading a weekly total across dates when checking billing boundaries.
7. Leave all four pre-selected metrics in the query: **Total Copilot Credits used**, **Session count**, **User limit**, and **Spending policy limit**. Do not remove or rename them.
8. Under **Conditions**, leave the population unfiltered for the first reconciliation, within your authorized partition. If you only need one service, click **Add condition** and select the available service field, such as **ServiceName**, then the exact Cowork value offered by your tenant. Do not add a license or active-user filter unless that exclusion is intentional. Record any filters so you compare like for like later.
9. Click **Select attributes**. Choose **Organization** and the department/cost-center attributes your chargeback needs, where available. Useful additional attributes are **Function/JobFunction**, **Country/Region**, **City**, **Manager**, and **BusinessUnit**. Click **Add to query**. Only attributes supplied to Viva can be selected; the report cannot invent missing HR data.
10. If your portal shows **Select spending policy and employee attributes**, include those options too. Spending-policy fields belong to the activity results; selected HR attributes can arrive in a separate people table joined by `PeopleHistoricalId`. In the documented custom-query output, `PeopleHistoricalId` and `IsCopilotLicensed` are included automatically.
11. Click **Run** in the upper-right corner.

The [Microsoft custom consumption-query walkthrough](https://learn.microsoft.com/en-us/viva/insights/advanced/analyst/ai-cost-query) shows these controls. Labels can vary by rollout; do not use dashboard-export table identifiers in place of a custom query.

#### 3. Wait for results and copy the two identifiers

1. Click **Analysis results** in the portal's left navigation.
2. Find the query by the name you entered. Wait for **Success** (or **Completed**, depending on the portal). Do not connect while it is Running, Stopped or Failed.
3. On that same query row, click **Link** / **Copy link** for the Power BI connection.
4. Copy the **Partition identifier** and **Query identifier** from the connection details. If shown as a link, its partition and query identifiers are separated by a slash. Copy each identifier separately, not the whole URL.
5. Keep both values with the query name. Do not use the Power BI workspace ID, tenant ID, friendly query name, or IDs from the Consumption Dashboard download.

#### 4. Open the connected report and load data

1. From this repository's file list, select **`Cowork Chargeback - Direct Query.pbit`**, then **Download raw file**. Download the file itself, not the GitHub HTML page. Do not choose `Cowork Chargeback - CSV.pbit` for this path.
2. Open the downloaded `.pbit` in **Power BI Desktop**. This template already contains the queries and report pages; do not create a blank report or rebuild it with **Get data**.
3. In the parameter prompt, paste the values as follows:

| Template parameter | Paste this value |
|---|---|
| `VivaPartitionId` | Partition identifier from your successful custom Consumption query |
| `VivaQueryId` | Query identifier from that same query |

4. Click **Load**. At the Viva Insights credentials prompt, choose **Organizational account**, click **Sign in**, use the work account with access to that query, then click **Connect**. If a connector-options dialog appears, use **Import**, **Pivoted**, **Row-level data**, and leave **Query Name** blank. The template supplies its own activity and people-table requests; do not paste a dashboard export's table name.
5. Wait for loading to finish, then click **Home > Refresh**. Resolve any errors rather than assuming a sign-in or a completed load proves the report is correct.
6. Save the report as a `.pbix`. To correct IDs later, use **Home > Transform data > Edit parameters**, change `VivaPartitionId` / `VivaQueryId`, then apply and refresh.

Both connection identifiers are blank in the distributed template. Leaving them blank opens an empty report without fetching Viva data; it is not a populated demo.

**Consumption output selection.** The template requests the verified M365 activity output `UserAIConsumptionActivity` and people metadata output `PeopleHistorical`. A Consumption query can produce several tables; its unnamed output can be GitHub model costs instead of M365 credits. CSV filenames such as `PersonM365CreditsMetrics.csv` do not establish connector `TableName` values. Only an explicit missing-output HTTP 404 permits a schema-validated legacy unnamed activity fallback. Authentication, throttling and server failures are surfaced rather than treated as missing data. Legacy fallback has native synthetic coverage, not a live older-query qualification. Additional outputs and columns are tolerated without combining GitHub money or GitHub AI Credits with M365 Copilot Credits.

**Required source contract.** The completed custom query must return explicit, nonblank `PersonId` and `MetricDate` values plus these metric headers: `CreditsUsed` (display name **Total Copilot Credits used**), `SessionCount` (**Session count**), `SpendingPolicyLimit` (**Spending policy limit**) and `UserLimit` (**User limit**). Case, spaces, underscores and hyphens are normalized. Missing critical headers, blank person/date values, invalid metrics and conflicting aliases fail explicitly instead of silently importing blanks. UPN or Entra ID is not substituted for `PersonId`. Null source limit values are supported; a missing limit header is not. HR attributes and `IsCopilotLicensed` are optional and are not invented when absent. Missing policy/service IDs load under **Not assigned**, but meaningful policy/service analysis requires those attributes in the source query.

#### 5. Check the report before sharing

1. Open **Consumption**, clear unintended slicer selections, and check that credits, sessions and users are populated for the expected service and dates. Use the **Cowork / Work IQ** service slicer to select the service you intend to review.
2. Compare the same population, services and period with the completed source-query results. The template's internal `BillingPeriodWeeks` default is **4 trailing weeks**, not automatically a calendar month; do not compare that window to a different source period.
3. Check department, organization and cost-center breakdowns. Blank groups can mean attributes were not selected, were not supplied to Viva, or the people-table lookup did not resolve. Successful credit loading alone does not prove HR enrichment worked.
4. Check the configured credit-rate and prepaid assumptions before treating a chargeback as invoice-equivalent. Report cost allocations are not proof of an actual bill.

The connected template includes **Consumption**, **PayGo Model**, **Prepaid + Paygo Modeling**, **Prepaid**, **Optimization**, **Forecast (Credits)**, **Glossary** and **Policy Chargeback**. Existing allocation choices and saved forecast/rate settings are retained. The forecast's saved usage/user growth settings are 5% per month, with a 12-month horizon and 1,000,000 monthly prepaid credits; review every assumption for your scenario.

<a id="policy-billing-attribution"></a>

#### Policy billing attribution

**Policy Chargeback** retains decimal credits at person / date / service / spending-policy / historical-people-key / observed-limit grain. It does not assign all of a person's usage to their first policy. Identical-grain source rows are summed, so the query must not mix overlapping summary and detail rows.

- **Billing department and cost centre are explicit policy assignments, not HR attributes.** With no mapping, **Not assigned** is expected. Policy names fall back to their IDs; a name alone does not establish a billing owner.
- Billing mapping is optional and is no longer shown in **Edit parameters**. For advanced setup, open **Transform data**, select the unloaded `PolicyMappingJson` query, and use **Advanced Editor** to return JSON text. For example, the following M expression builds one assignment without requiring escaped JSON quotes. Replace the illustrative ID with the actual policy ID. Leave the query returning `"[]"` if no mapping is needed; no additional API is required.

  ```powerquery
  Text.FromBinary(Json.FromValue({
      [SpendingPolicyId = "policy-id-from-your-query", Department = "Research", CostCentre = "CC-100"]
  }))
  ```

- Policy names and included services can also be supplied through an optional local `M365SpendingPolicyMetaData` / `SpendingPolicyMetaData` CSV using the existing `DataFolder` query. Required headers are `SpendingPolicyId` and `Name`; `PlanLimit`, `UserLimit` and `IncludedServices` are optional. These are filename matches, not connector routes. Duplicate normalized IDs and malformed metadata fail explicitly. Explicit mapping names take precedence. No live policy-metadata connector route has been qualified; current metadata does not replace changing or null observed historical limits.
- Allowed JSON fields are `SpendingPolicyId` (required), `Name`, `Department`, `CostCentre`, `BillingOwner` and `ChargeCode`. Values must be text or null. Unknown fields, malformed JSON, blank/zero IDs and duplicate normalized policy IDs fail refresh. IDs are trimmed and lowercased. The mapping is a **current assignment applied to all selected periods**, not an effective-dated billing history. Keep real mappings out of public source control.
- Historical HR attributes match only by `PeopleHistoricalId`; they do not silently fall back to current HR. Current HR uses the latest observed historical key. Conflicting historical attributes fail instead of multiplying facts or selecting arbitrary HR. The existing `Org` person key contains the source `PersonId` despite its internal `UserPrincipalName` column name. The headcount population is the consumption identity spine, including zero-credit people; employees absent from activity cannot be invented from historical keys alone.
- Usage, headcount and hybrid allocation choices are preserved. Prepaid allocation is calculated once at the selected **current HR department** scope, then attributed to policy/user leaves. Billing/policy filters do not reapply the pool. Period and service filters define a new allocation scenario; the policy page uses the selected source dates, not an implicit `BillingPeriodWeeks` cutoff. Hybrid totals sum department caps; idle-person headcount allocations go to **Not assigned**.
- People are distinct and **not additive across policies**. Shared policy caps and per-user limits are observed limits, not additive invoice amounts, prepaid balances or reserved entitlements. Cost outputs are allocation estimates, not invoices.
- Fractional credits and limits are preserved through the user billing calculations, budget bands and policy model. Usage strictly greater than the applicable allowance is over limit; equality is not. Legacy allowance retains its maximum-observed per-person convention, using a positive user limit first and otherwise a policy limit; a missing final allowance becomes zero. Zero/null are not an unlimited sentinel. Use the policy-grain observed measures for changing policy limits rather than treating a maximum as a historical balance.

**Security and qualification:** no RLS roles are configured in this template. The empty `SecurityFilter` helper is not access control; configure and validate any required security before sharing. The corrected model completed an authorized live Desktop refresh and source reconciliation. The exact clean, native-exported PBIT was reopened with blank identifiers and exercised with synthetic fixtures covering fractional limits, three populated HR departments, historical moves, multi-policy users, allocation methods, metadata joins and connector failures. All eight pages were inspected for loading/visual errors. These checks do **not** qualify every tenant, production-scale performance, invoice accuracy, sensitivity-label protection or Power BI Service refresh/security. Live data and connection identifiers are not included in the distributed PBIT. Upstream connector errors still propagate; success with the tested query does not fix every HTTP 500.

**Known forecast limitation:** the existing floating-step growth selector can omit the intended 100% endpoint. Supported selector values were exercised; the range-generation behavior is unchanged.

#### 6. Publish and enable both refreshes

1. In Power BI Desktop, click **Home > Publish** and choose the authorized workspace.
2. Open that workspace in [Power BI Service](https://app.powerbi.com/). Find the published **semantic model** (formerly dataset), click **... > Settings**, and configure its **Data source credentials** or **Gateway and cloud connections**, as offered. Sign in to the Viva Insights source with an authorized organizational account.
3. On the semantic model, configure **Scheduled refresh** / **Refresh**, turn the schedule on, select the time zone and refresh times, and save. Schedule it after the Viva source query has completed, not while its results are still being prepared.
4. In Viva **Analysis results**, confirm **Auto-Refresh** is still **On** for the source query. Only its owner can change that toggle. Power BI refresh does not run the Viva query for you.
5. In the workspace, run **Refresh now** on the semantic model. Open **Refresh history**, wait for **Completed**, then reopen the report and confirm the expected dates and values. Recheck after the next source cycle to verify new data arrives.

> **Both refreshes are required.** Viva refresh updates the saved query results; Power BI refresh imports those results. Neither makes this a real-time report. If you clone, replace, edit or re-save the source query, copy its current connection details again and update the template parameters if the identifiers changed. Preserve existing results before editing; **Clone query** is safer when you need to keep them.

#### If something is missing

| What you see | What to check next |
|---|---|
| No Consumption query option | Insights Analyst role, correct partition, licensing and feature availability with the Viva administrator |
| No data or a connector error | Query reached Success; both IDs came from the same custom query; source account can access it; filters and dates actually contain usage |
| Credits load but org groups are blank | Selected HR attributes have values in the query's people output; inspect `VivaPeopleTable` in Power Query. Do not fix this by granting broader tenant access or changing privacy settings |
| Report stays on old dates | Viva query Auto-Refresh and Power BI scheduled refresh are both enabled; check both completion times and Power BI Refresh history |
| Connector offers DirectQuery | Choose Import. DirectQuery mode is no longer supported for this connector |
| `VivaConsumptionSchema`, `VivaConsumptionValue` or identity/alias conflict | Use the completed custom Consumption query and required headers above; correct the source contract or conflicting identities rather than padding missing metrics or substituting UPN |
| Policy billing groups show Not assigned | Supply the optional explicit billing mapping if needed; HR departments are deliberately not used as billing substitutes |
| Default connector output contains GitHub model costs, or a CSV-derived table name returns 404 | Use the updated template, which requests `UserAIConsumptionActivity`; do not rename monetary Cost to CreditsUsed or assume CSV filenames are connector selectors |
| People metadata fails with 401, 403, 429 or 500 | Resolve the reported source authorization, throttling or service failure; it is not the same as a successful people table without HR attributes |

References: [Create a custom consumption query](https://learn.microsoft.com/en-us/viva/insights/advanced/analyst/ai-cost-query), [find results and connection IDs](https://learn.microsoft.com/en-us/viva/insights/advanced/analyst/query-results), and [connector modes and refresh](https://learn.microsoft.com/en-us/viva/insights/advanced/analyst/power-bi-connector).

**Connected-template update (December 21, 2026):** verified multi-output M365 connector selection, end-to-end fractional limits/credits, stricter source-error handling, historical HR and optional policy-metadata validation, and optional billing mapping removed from setup parameters. The eight-page design and financial scenario defaults are retained. Only `Cowork Chargeback - Direct Query.pbit` and its setup guidance are updated; CSV/demo files, earlier previews and the reading-guide assets are unchanged.

**Add your own slice or rollup (optional)**

For CSV Import, add the custom column to the Entra directory CSV, keyed by `userPrincipalName`. For the Viva-connected template, select the employee attribute in the Consumption query. After refresh, confirm the column appears on `Org` before exposing it in **Slice By**. Select the **Slice By** table and add a line before the closing `}` in its formula bar:

```DAX
("Custom Division", NAMEOF('Org'[CustomDivision]), 11)
```

Use the display label, the real `Org` column, and the next sort number.

</details>

<a id="csv-import-variant"></a>

<details>
<summary><strong>2. Alternative: CSV Import and synthetic demo</strong></summary>

### Manual CSV workflow

Use this route for manual Microsoft 365 admin center exports or the synthetic demo. It is not required for the recommended Viva-connected setup above.

#### Step 1. Gather the two data exports

This variant reads **two CSV exports** joined on user principal name through Power Query parameters.

> **Export 1:** Microsoft 365 admin center > Copilot > Cost management > Consumption > Export CSV.
>
> **Export 2:** Microsoft Entra admin center > Identity > Users > All users > Download users, with any additional directory attributes obtained through an authorized Graph export as needed.

<details>
<summary><strong>Detailed field requirements</strong></summary>

**Export 1: Copilot credit consumption** (one row per user):

| Field | Description |
|-------|-------------|
| `Display Name` | The user's display name |
| `User Principal Name` | The user's work email and join key |
| `Monthly credit limit` | The user's reported monthly credit limit, not a reserved credit balance |
| `Monthly credits used` | Credits the user consumed this month |
| `User ID` | The user's object identifier |
| `Microsoft 365 Copilot license` | Whether the user holds a Copilot license |
| `Last activity date` | Date of the user's most recent Copilot activity |
| `Session Count` | Number of Copilot sessions in the period |
| `% Used` | Monthly credits used as a percentage of the limit |

This export is a single credit stream, not a service-level breakdown. The reported limit comes from the source; check the rate and prepaid assumptions separately.

**Export 2: Microsoft Entra org directory** (one row per user):

| Field | Description |
|-------|-------------|
| `userPrincipalName` | The user's work email and join key |
| `displayName` | The user's display name |
| `department` | Department attribution, slicers and RLS |
| `jobTitle` | Job title |
| `jobFamily` | Org-specific job-family grouping |
| `city` | City |
| `country` | Country |
| `costCenter` | Org-specific cost center |
| `manager` | Manager UPN or display name, if supplied |
| `businessUnit` | Org-specific business unit |

Keep the expected headers. Every credit user needs a matching directory key for department attribution. A directory field absent from the source cannot be inferred by the report. The standard bulk download does not guarantee every attribute above, particularly manager; use an authorized directory export or approved HR mapping for missing fields. `jobFamily`, `costCenter`, and `businessUnit` require org-specific mapping.

</details>

#### CSV Import quick reference

1. Produce the credit-consumption CSV and directory CSV with the fields above. Do not substitute the Viva custom-query activity file for the MAC monthly export expected by this template.
2. Open `Cowork Chargeback - CSV.pbit` in Power BI Desktop.
3. Set `CreditCsvPath` to the credit CSV and `EntraCsvPath` to the directory CSV, then click **Load**.
4. Click **Refresh**. Check credits, users and department attribution against the same source period, and review all six report pages.
5. To update it later, obtain fresh exports, retain or update the two file paths, and refresh. This is the manual alternative; for scheduled imports without recurring file handling, use [Viva-connected setup](#direct-query-variant).

#### Demo data quick reference

1. Open `Cowork Chargeback - CSV.pbit` in Power BI Desktop.
2. Set `CreditCsvPath` to `demo data\cowork_billing_synthetic.csv`.
3. Set `EntraCsvPath` to `demo data\entra_org.csv`.
4. Click **Load**, then explore the Consumption, Chargeback (PayGo), Prepaid Allocation, Optimization, Forecast, and Glossary pages. Synthetic data is not customer validation.

</details>

### The report pages

1. **Consumption** - credit usage, users, sessions and group breakdowns.
2. **Chargeback (PayGo)** - consumption allocated to departments at the configured credit rate.
3. **Prepaid Allocation** - configured prepaid-pool and rate assumptions, selectable allocation methods, covered usage and estimated PAYGO exposure.
4. **Optimization** - usage intensity, top consumers and group concentration.
5. **Forecast (Credits)** - scenario projections using selected growth and prepaid assumptions.
6. **Glossary** - definitions, assumptions and data limitations.

---

### Next Steps

<details>
<summary><strong>Validation & Troubleshooting</strong></summary>

<br>

**Checklist for success:**
- No errors on load
- Fields pane includes the expected tables (`CoworkBilling`, `Org`)
- Consumption visuals populate (not all blank)

**Common Mistakes & Fixes**

| Symptom | Cause | Fix |
|---------|-------|-----|
| Blank visuals | Missing required column(s) | Re-export with the full column set |
| Missing slicers/labels | No `department` / `country` in directory export | Add the attributes and re-export |
| Credits not attributed to a department | UPNs in the credit export have no matching directory row | Reconcile the two exports on user principal name |
| Utilization or over-limit looks wrong | `Monthly credit limit` missing from the credit export | Re-export Export 1 with the monthly credit limit column |
| Load error | CSV open in Excel | Close the file and retry |
| Wrong file loaded | Parameter points to the wrong path | Re-check `CreditCsvPath` and `EntraCsvPath` |
| Viva-connected refresh fails | Query not complete, wrong IDs, expired credentials or changed source query | Follow the [connected setup walkthrough](#direct-query-variant); copy current IDs and check source access |
| Viva-connected report returns blank org attributes | HR attributes absent, empty or people-table lookup unresolved | Check selected attributes and `VivaPeopleTable`; credit loading alone does not validate enrichment |

</details>

<details>
<summary><strong>Publish / Distribute</strong></summary>

<br>

- Save your PBIX file after setup.
- Publish to a Power BI workspace: **File → Publish → Publish to Power BI**.
- For CSV Import, refreshes are manual: re-export the files, keep or update the same parameter paths, then refresh.
- For the Viva-connected template, enable source-query Auto-Refresh in Viva **and** scheduled refresh on the Power BI semantic model. The filename says Direct Query; the connection mode is Import.

</details>

<details>
<summary><strong>Interpretation & Storytelling</strong></summary>

<br>

Use the included guide to frame your narrative and drive action:

- **Report reading guide:** [Cowork Chargeback - Report Reading Guide.pptx](./Cowork%20Chargeback%20-%20Report%20Reading%20Guide.pptx)

Use the guide to:
- Create a leadership-ready credit usage & chargeback review
- Explain how chargeback is calculated at $0.01 per credit
- Highlight departments trending toward their monthly credit limit
- Recommend reallocation and recognition actions per department

</details>

<details>
<summary><strong>Monitor with Refresh</strong></summary>

<br>

- For **CSV Import** (`Cowork Chargeback - CSV.pbit`): re-export the two CSVs on your cadence (e.g. monthly), overwrite the files, and refresh the report.
- For the **Direct Query variant** (`Cowork Chargeback - Direct Query.pbit`): publish to the Power BI Service and set a **scheduled refresh**. The report then updates on its own, no re-export or re-point needed. This is the recommended path for ongoing, automated monitoring.
- Verify each period that a fresh window of credit data appears.
- Track consumption, department attribution, and usage intensity regularly so owners can act.

</details>

<details>
<summary><strong>Row Level Security (RLS) — Restrict Who Sees What</strong></summary>

<br>

Row Level Security (RLS) controls which rows of data each viewer can see — for example, showing a department lead only their own department's credit usage. This report ships with two roles. Setup happens in two places: **Power BI Desktop** (define roles) and **Microsoft Fabric** (assign members).

This report's roles:

| Role | What it sees |
|------|--------------|
| **All Org (Admin)** | Unrestricted — every department. For finance and program leads. |
| **Department Admin** | Only the viewer's own department, via a `USERPRINCIPALNAME()` filter on the `SecurityFilter` table. |

### Step 1 — Define roles in Power BI Desktop

1. Open the report in **Power BI Desktop**.
2. Go to the **Modeling** tab → click **Manage roles**.
3. The `All Org (Admin)` and `Department Admin` roles are already defined. To add or adjust a department-scoped filter, use a DAX filter that returns `TRUE` for the rows the role may see.

   **Common filters:**

   | Goal | DAX filter |
   |------|-----------|
   | Filter by Department | `Org[Department] = "Finance"` |
   | Filter by Country | `Org[Country] = "US"` |
   | Show only the viewer's own department | `SecurityFilter[UserPrincipalName] = USERPRINCIPALNAME()` |

4. Click **Save**.
5. **Test (recommended):** in the **Modeling** tab, click **View as**, select a role, and confirm the report filters correctly. Click **Stop viewing** when done.

### Step 2 — Publish the report

Publish as normal: **File → Publish → Publish to Power BI** and select your workspace. The roles you defined are included automatically.

### Step 3 — Assign members to roles in Microsoft Fabric

1. Go to [app.fabric.microsoft.com](https://app.fabric.microsoft.com) and open your workspace.
2. Find the **semantic model** (dataset icon — not the report itself).
3. Click the **three-dot menu (...)** next to it and select **Security**.
4. On the left, click a role name. On the right, search for a person's name, email address, or Azure AD security group, then click **Add**.
5. Repeat for all roles, then click **Save**.

> **Tip:** Use Azure AD security groups rather than individual emails. When someone joins or leaves a team, you update access in Azure AD instead of returning to Fabric.

**Important notes:**
- Workspace admins and report owners always see all data — RLS does not apply to them.
- A viewer with no role assigned sees no data at all. Make sure every intended viewer is in at least one role.
- A viewer assigned to multiple roles sees the union of access from all roles (OR logic, not AND).
- RLS applies to all reports built on the same semantic model.

</details>

</details>

</details>

---

<details>
<summary><strong>🤓 Nerd Corner</strong></summary>

<br>

The CSV Import variant exposes two source paths as Power Query parameters: `CreditCsvPath` and `EntraCsvPath`. Swapping in a fresh extract is a parameter change and a refresh, with no model edits. The Viva Direct Query variant replaces those file parameters with `VivaPartitionId` and `VivaQueryId`, so the same model can refresh from a saved Viva Insights Consumption query. Department attribution, chargeback tracking, the usage cohorts, and standout individuals all derive from the same star schema: a single `CoworkBilling` fact joined many-to-one to the `Org` directory on user principal name, alongside an `Assumptions` table holding the money knob (`RatePerCredit`, $0.01 per credit) and a `SecurityFilter` table for RLS.

</details>

---

<details>
<summary><strong>💬 Feedback</strong></summary>

<br>

We want to hear your feedback and suggestions. Please reach out to jordanking@microsoft.com.

</details>

---

<details>
<summary><strong>🔔 Stay Updated</strong></summary>

<br>

- ⭐ **Star this repository** to receive notifications about new template versions
- 👀 **Watch** for updates and announcements
- 🔄 Check back regularly for new features and improvements

</details>

---

<a id="changelog"></a>

## Changelog

All notable changes to the Cowork Credit Chargeback template and report.

### 2026-10-02

**Direct Query variant**
- **New "Prepaid" page** - credits used, selectable prepaid rate, a prepaid credits procured slider (now up to 200M), a per-group prepaid chargeback table and chart, plus **savings vs the $0.01 PayGo rate**.
- **Fixed the prepaid allocation math.** "Prorated based on credits used" / "by employee count" now cover each visible row in proportion to its own share of the selected total, correct at any grain (organization, department, user, grand total). Renamed the allocation table's "Overage (PAYGO)" column to "PayGo".
- **Removed "Top User (Credits)"** from every page.
- **Replaced "% of User Limit"** in the Consumption matrix with a contextual average - average per active user at the group/total level, daily average credits at the person level - and added average per active user to the Consumption KPI card.
- **Removed Usage Intensity** slicers from the PayGo page.
- `BillingPeriodWeeks` and `DataFolder` are no longer prompted on open (internal); only `VivaPartitionId` and `VivaQueryId` are requested.

### 2026-10-01

**Added**
- **Direct Query variant** (`Cowork Chargeback - Direct Query.pbit`) - connects live to Viva Insights through the Advanced Insights connector instead of CSV exports. Prompts for `VivaPartitionId` and `VivaQueryId` on open and, once published, supports **scheduled refresh** for automated updates. See [Direct Query variant](#direct-query-variant).

**Changed**
- **Removed the per-user limit framing.** The per-user spending limit is a soft, unbilled cap, so utilization and allowance against it are not real billed figures. Consumption KPIs drop Total Credit Allowance and Utilization % and the allowance reference line; the Chargeback page drops the % Users Over Limit tile and line; the Optimization page is repurposed to usage-intensity and top-consumer views. Chargeback bills the credits a group consumed at the configured rate per credit.

### 2026-08-18

**Changed**
- **Chargeback is now billed on consumption above allowance (PayGo overage).** Under the 22 Jul 2026 Cowork spending-policy change, per-user spending limits are soft - the task still completes and the excess is not billed - so the Chargeback page now reflects PayGo overage rather than a figure that is never invoiced.
- **Prepaid allocation "Limited to budgeted allowances" now respects the pool.** The model previously ignored the prepaid pool and could report coverage above the pool size; total coverage is now capped at the procured pool.

**Removed**
- **Billing Models page** and **Appendix: FOCUS Cost View** - no longer part of the report.

### 2026-07-23

**Added**
- **Billing Models page** - compare the same monthly consumption under PAYGO, Prepaid (credit-pack), and Hybrid pricing per department, with an adjustable prepaid-rate slider and a cheapest-model flag.
- **Prepaid Allocation page** - enter a procured prepaid credit pool (e.g. 2M credits) and see, per department, how it is allocated (priority fill), what is covered, and where the pay-as-you-go (PAYGO) gap falls; pool-coverage KPIs and a covered-vs-gap chart.
- **Optimization & Limits** (renamed from "Optimization") - a utilization-band chart (Under 50% through Over 100%) and an all-user watchlist sorted by % of limit, to surface users approaching or over their allowance.

**Changed**
- Unified the page banner (white header) across every page for a consistent look.
- Softened the report color palette to a muted / pastel scheme.

**Model**
- New what-if parameters: **Prepaid Rate per Credit** and **Prepaid Credits Procured**.
- New measures for the billing-model comparison and prepaid-pool allocation (fair-share and priority-fill), plus **Utilization Band** columns.

### 2026-07-16 - Baseline

- Initial Cowork Credit Chargeback template: two-CSV Power Query load (Copilot consumption + Microsoft Entra directory), RLS-ready model, executive / department / cost-center chargeback, credit optimization, forecast, glossary, and a FOCUS cost appendix.

---

<a id="related-resources"></a>

## 🔗 Related Templates & Tools

**Additional Resources:** [Analytics Hub](https://microsoft.github.io/Analytics-Hub/)

📥 **[Click Here to Download All Files](https://github.com/microsoft/CreditUsage/archive/refs/heads/main.zip)**

---

<a id="email-your-admin"></a>

## 📧 Email Your Admin

**Recommended Viva setup: send this request to your Viva Insights administrator or analyst.** This path does not require the two MAC/Entra CSV exports.

```text
Please help me set up the Cowork Chargeback report from Viva Insights.

I need an Insights Analyst with access to the intended partition and consumption
data to create a custom Consumption query in analysis.insights.cloud.microsoft.
Please use the required period, Day grouping and Auto-Refresh, retain all four
consumption metrics, and select the Organization/department/cost-center attributes
that are available and approved for our analysis. Record any service or population
filters. Do not broaden identifiable-export or privacy access without approval.

After Run reaches Success in Analysis results, please provide the Partition
identifier and Query identifier from Link / Copy link and confirm the refresh
owner/cadence. No raw user-level CSV or identifiers need to be sent by email.

I will use those IDs in Cowork Chargeback - Direct Query.pbit, authenticate with
an authorized account, check source/report totals and configure Power BI refresh.
The filename says Direct Query, but the connector uses Import mode. Both source
query Auto-Refresh and Power BI semantic-model scheduled refresh are needed.

Setup: https://github.com/microsoft/CreditUsage#direct-query-variant
```

<details>
<summary><strong>CSV alternative only: request the two manual exports</strong></summary>

The older email shortcut below is for the CSV alternative, not a prerequisite for Viva setup. Use your organization's approved secure transfer location for exports rather than replying with personal data attached.

> **[📨 Email Prerequisites to Your IT Admin](mailto:?subject=Action%20Required%3A%20Data%20Export%20Needed%20for%20Credit%20Usage%20%26%20Chargebacks%20Report%20%28Power%20BI%29&body=To%3A%20IT%20Admin%20/%20Microsoft%20365%20Copilot%20Administrator%20/%20Data%20Owner%0ARe%3A%20Credit%20Usage%20%26%20Chargebacks%20%28CreditUsage%29%20-%20Power%20BI%20Report%20Setup%0A%0A%0AWHAT%20THIS%20REPORT%20DOES%0A%0AThe%20Credit%20Usage%20%26%20Chargebacks%20report%20is%20a%20Power%20BI%20report%20that%20monitors%20Copilot%0Acredit%20consumption%20across%20the%20organization.%20It%20attributes%20credits%20to%20departments%0Aand%20cost%20centers%2C%20tracks%20each%20team%27s%20usage%20against%20its%20monthly%20credit%20limit%2C%20and%0Asurfaces%20over-limit%20teams%20and%20standout%20individuals%20so%20owners%20can%0Areallocate%20credits%20and%20focus%20recognition.%20To%20build%20it%2C%20I%20need%20two%20data%20exports%20described%20below.%0A%0A%0ADATA%20SOURCES%20REQUIRED%0A%0A1.%20Copilot%20credit%20consumption%20export%20%28per-user%20credit%20breakdown%29%0A2.%20Microsoft%20Entra%20org%20directory%20export%20%28maps%20each%20user%20to%20department%2C%20job%20title%2C%20country%2C%20and%20manager%29%0A%0AFormat%3A%20CSV%20%28one%20row%20per%20user%29.%20The%20report%20connects%20to%20both%20files%20via%20two%20Power%0AQuery%20parameters%20-%20no%20database%20connection%20required.%0A%0A%0AREQUIRED%20FIELDS%20-%20DO%20NOT%20REMOVE%20OR%20RENAME%0A%0AExport%201%20-%20Copilot%20credit%20consumption%20%28one%20row%20per%20user%29%3A%0A-%20User%20Principal%20Name%0A-%20Monthly%20credit%20limit%0A-%20Monthly%20credits%20used%0A-%20Microsoft%20365%20Copilot%20license%0A-%20Last%20activity%20date%0A-%20Session%20Count%0A%0AExport%202%20-%20Microsoft%20Entra%20org%20directory%20%28one%20row%20per%20user%29%3A%0A-%20userPrincipalName%0A-%20displayName%0A-%20department%0A-%20jobTitle%0A-%20city%0A-%20country%0A-%20manager%0A%0A%28jobFamily%2C%20costCenter%2C%20and%20businessUnit%20are%20org-specific%20add-ons%20-%20not%20standard%20Entra%20fields%29%0A%0AThe%20two%20files%20join%20on%20the%20user%20principal%20name.%20Every%20user%20in%20the%20credit%20export%0Ashould%20have%20a%20matching%20row%20in%20the%20directory%20export%2C%20or%20those%20credits%20will%20not%20be%0Aattributed%20to%20a%20department.%0A%0A%0AINSIGHTS%20THIS%20REPORT%20PROVIDES%0A%0A-%20Executive%20overview%3A%20total%20credits%20used%2C%20credit%20limit%2C%20utilization%20%25%2C%20and%20chargeback%20%24%0A-%20Utilization%20detail%3A%20monthly%20credits%20used%20vs%20limit%2C%20sessions%2C%20and%20%25%20used%20per%20user%0A-%20Over-limit%20status%3A%20which%20departments%20are%20near%20or%20over%20their%20monthly%20credit%20limit%0A-%20Usage%20cohorts%20and%20standout%20individuals%3A%20how%20each%20user%20ranks%20by%20monthly%20credits%20used%2C%0A%20%20and%20who%20stands%20out%20vs%20their%20department%20average%0A-%20Department%20attribution%3A%20credits%20rolled%20up%20by%20department%20and%20cost%20center%20for%0A%20%20chargeback%0A%0A%0AROLES%20%26%20PERMISSIONS%20REQUIRED%0A%0A-%20Produce%20the%20Copilot%20credit%20consumption%20export%3A%20Microsoft%20365%20Copilot%20/%20billing%0A%20%20administrator%0A-%20Produce%20the%20Microsoft%20Entra%20org%20directory%20export%3A%20identity%20/%20directory%20owner%0A-%20Open%20and%20configure%20the%20template%3A%20Power%20BI%20Desktop%20user%0A%0A%0ASOFTWARE%20REQUIREMENTS%0A%0A-%20Power%20BI%20Desktop%20-%20required%20to%20open%20the%20.pbit%20template%20file%0A-%20Access%20to%20the%20Copilot%20consumption%20data%20and%20the%20Microsoft%20Entra%20directory%0A%0A%0ACONNECTION%20OPTION%0A%0ACSV%20Import%20%28.pbit%29%3A%20place%20the%20two%20exports%20on%20disk%2C%20open%20the%20template%2C%20and%20set%20the%0ACreditCsvPath%20and%20EntraCsvPath%20parameters%20to%20the%20two%20file%20paths.%20Refresh%20to%20load.%0A%0A%0APlease%20reply%20with%20the%20two%20CSV%20exports%20%28or%20the%20file%20paths%29%20and%20I%20will%20complete%20the%0Asetup.)**

---

**Found this useful? ⭐ Star this repo to help others discover it!**

</details>

That's it! 🚀
