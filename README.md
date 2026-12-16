# A-B-Testing-Analysis
A/B testing analysis using SQL and Tableau to compare user behavior, track conversion-related events, and explore differences between two experiment groups.


# A/B Testing Analysis | SQL & Tableau

## About the Project

This project focuses on analyzing an A/B test for an e-commerce business. The main goal was to compare two experiment groups (Group 1 and Group 2) and explore differences in user behavior and activity.

Using SQL in Google BigQuery, I prepared and combined data from multiple tables, calculated key activity metrics, and organized the results for further analysis.

The final dataset was connected to Tableau Public, where I created an interactive dashboard to compare the two groups across different events, countries, devices, continents, and traffic channels.

**[View Interactive Tableau Dashboard](https://public.tableau.com/views/ABtest_17971104824530/ABtest?:language=en-US&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link)**

## Project Objectives

The analysis was focused on the following questions:

- How are users distributed between the two test groups?
- Are there differences in user activity between Group 1 and Group 2?
- How do key e-commerce events compare between the groups?
- Which devices are most commonly used?
- How are users distributed across countries and continents?
- Which traffic channels bring the most sessions?
- Are there noticeable differences in account creation and purchase-related activity?

## Data Sources

The project uses data from the following tables in Google BigQuery:

| Table | Description |
|---|---|
| `ab_test` | Information about test groups and session IDs |
| `session` | Session dates and identifiers |
| `session_params` | Country, device, continent, and traffic channel |
| `order` | Information about sessions with orders |
| `event_params` | User events recorded during sessions |
| `account_session` | Connection between accounts and sessions |

The tables were joined using `ga_session_id` to connect user sessions with experiment groups and their activity.

## SQL Analysis Process

The SQL query was organized into several Common Table Expressions (CTEs) to make the data preparation process easier to understand and maintain.

### 1. Session Information

The first CTE, `session_info`, combines experiment data with session details.

It collects the following dimensions:

- Date
- Country
- Device
- Continent
- Traffic channel
- Test name
- Test group

This dataset serves as the main source for all further calculations.

### 2. Sessions with Orders

The `session_with_orders` CTE identifies sessions that resulted in an order.

The `COUNT(DISTINCT o.ga_session_id)` function was used to count unique sessions containing orders.

This metric helps compare purchase-related activity between the two experiment groups.

### 3. Event Analysis

The `events` CTE calculates the number of user events for each test group.

The analysis includes events such as:

- `first_visit`
- `page_view`
- `view_item`
- `view_promotion`
- `add_to_cart`
- `add_shipping_info`
- `add_payment_info`
- `begin_checkout`
- `user_engagement`
- `scroll`

The results are grouped by date, country, device, continent, channel, test, test group, and event name.

### 4. Session Count

The `session` CTE calculates the total number of unique sessions using `COUNT(DISTINCT ga_session_id)`.

This metric provides an overview of user activity and helps compare traffic between the groups.

### 5. New Account Count

The `account` CTE uses the `account_session` table to calculate the number of sessions associated with new account registrations.

This makes it possible to compare account-related activity between Group 1 and Group 2.

### 6. Combining All Metrics

In the final step, all calculated metrics are combined using `UNION ALL`.

The resulting dataset contains:

- Date
- Country
- Device
- Continent
- Channel
- Test
- Test group
- Event name
- Metric value

Different activity metrics are stored in a single `value` column, while `event_name` identifies the type of activity.

This structure makes the dataset convenient for visualization and comparison in Tableau.

## Key Findings

The Tableau dashboard provides an overview of user activity and highlights differences between the two experiment groups.

### 1. Group Distribution

Both groups have an equal share of users:

- Group 1 — 50%
- Group 2 — 50%

This provides a balanced starting point for comparing their activity.

### 2. Device Distribution

Desktop and mobile devices account for most user activity.

- Desktop — approximately 58%
- Mobile — approximately 39%
- Tablet — approximately 3%

The distribution is very similar across both groups.

### 3. Traffic Channels

The main traffic sources are:

- Organic Search — 35%
- Paid Search — 26%
- Direct — 23–24%
- Social Search — 9%
- Undefined — 7–8%

The channel distribution is also quite similar between the groups.

### 4. Geographic Distribution

The dashboard allows users to compare both groups across different continents and countries.

The main continental shares shown in the visualization are approximately:

- Americas — 55%
- Asia — 24%
- Europe — 19%

The remaining share comes from Africa and Oceania.

Country-level filters make it possible to explore the distribution in more detail.

### 5. Event Comparison

One of the main parts of the analysis is the comparison of user events between Group 1 and Group 2.

The dashboard shows the following differences:

| Event | Group 1 | Group 2 | Difference |
|---|---:|---:|---:|
| add_payment_info | 1,988 | 2,229 | +12.12% |
| add_shipping_info | 3,034 | 3,221 | +6.16% |
| add_to_cart | 1,395 | 1,366 | -2.08% |
| begin_checkout | 3,784 | 4,021 | +6.26% |
| first_visit | 30,596 | 30,512 | -0.27% |
| new account | 3,823 | 3,681 | -3.71% |
| page_view | 191,543 | 198,050 | +3.40% |
| scroll | 73,244 | 73,376 | +0.18% |
| session | 45,362 | 45,193 | -0.37% |
| session with orders | 4,514 | 4,526 | +0.27% |
| session_start | 45,905 | 45,649 | -0.56% |
| user_engagement | 171,788 | 179,081 | +4.25% |
| view_item | 62,335 | 65,337 | +4.82% |
| view_promotion | 29,188 | 29,117 | -0.24% |

**Main observations:**

- Group 2 shows higher activity in `add_payment_info`, with an increase of 12.12%.
- `add_shipping_info` and `begin_checkout` also increased in Group 2.
- Product views (`view_item`) increased by 4.82%.
- The number of new accounts was 3.71% lower in Group 2.
- The number of sessions with orders was almost identical between the groups.

These differences provide useful directions for further investigation of user behavior.

*Note: These are descriptive comparisons. Statistical significance has not been established by the SQL query or dashboard presented here.*

## Tableau Dashboard

The final dataset was visualized in Tableau Public.

The dashboard includes:

- Comparison of Group 1 and Group 2.
- User distribution across devices.
- Geographic distribution by continent and country.
- Traffic channel comparison.
- Detailed comparison of user events.
- Event counts and percentage differences between groups.

**Interactive filters:**

- Date
- Channel
- Country
- Device

These filters allow users to explore the results from different perspectives and focus on specific audience segments.

**[Open Tableau Dashboard](https://public.tableau.com/views/ABtest_17971104824530/ABtest?:language=en-US&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link)**

## Technologies Used

- SQL
- Google BigQuery
- Tableau Public

## Skills Demonstrated

This project demonstrates practical experience with:

- A/B testing data analysis
- SQL query writing
- Common Table Expressions (CTEs)
- INNER JOIN
- UNION ALL
- COUNT and COUNT(DISTINCT)
- GROUP BY
- Data aggregation
- Data transformation
- Working with event-based data
- User behavior analysis
- Comparing experiment groups
- Calculating percentage differences
- Data visualization
- Building interactive Tableau dashboards
- Presenting analytical findings

## Project Limitations

A few points should be considered when interpreting the results:

- The dashboard presents descriptive differences between the groups.
- No statistical significance tests or p-values are included in the provided SQL query.
- Event counts alone do not represent conversion rates, as they are not normalized by the number of users or sessions.
- The analysis shows differences in recorded activity but does not establish that the experiment caused those differences.

## Final Summary

This project demonstrates how SQL and Tableau can be used together to analyze A/B testing data and explore user behavior.

By combining session information, user events, account activity, and order-related data, I created a dataset that allows two experiment groups to be compared across multiple dimensions.

The Tableau dashboard makes these comparisons easier to understand through interactive filters and visualizations.

The analysis provides an overview of user activity, highlights differences between the groups, and creates a foundation for further statistical testing and business decisions.
