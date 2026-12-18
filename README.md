# OM 621: Transportation Cost Estimation and Forecasting

**Advanced Visual Analytics | California State University San Marcos**

## Project Overview

This project was completed as part of OM 621 Advanced Visual Analytics. For the course, we were given a hypothetical business scenario focused on improving transportation cost estimation and forecasting. I selected e.l.f. Beauty as the company to apply the scenario to and explored how data analytics could help address the proposed business challenge.

The scenario focuses on the time between when a shipment takes place and when its transportation invoice is received. This delay can make it difficult for a company to have a complete picture of its transportation spending at a given time. Using Python and Power BI, we analyzed shipment and invoice data to explore transportation activity, invoice delays, spending patterns, and forecasting opportunities.

The goal was to demonstrate how data analytics could help a company estimate transportation costs before all invoices arrive and make more informed budgeting decisions.

## Executive Summary

The project explored a hypothetical transportation cost management challenge using e.l.f. Beauty as the selected example company. The analysis focused on understanding invoice delays, identifying patterns in transportation spending, and exploring how historical data could support cost forecasting.

Using Python, we examined shipment and invoice dates, transportation modes, manufacturing sites, regions, and invoice amounts. The analysis showed that invoice delays varied across transportation modes, with some modes experiencing considerably longer delays than others. We also explored the relationship between invoice amounts and delays, along with monthly transportation spending patterns.

Power BI was then used to create an interactive dashboard that presents the data through an overview, delay analysis, forecasting, and a page explaining the project data and terminology.

Overall, the project demonstrates how Python and Power BI can be used together to turn shipment and invoice data into useful information for transportation cost monitoring and forecasting. While the scenario is hypothetical, the analysis illustrates how a company such as e.l.f. Beauty could potentially use these tools to better understand transportation spending and support budgeting decisions.

## Assignment 1: Business Problem and Storyboard

### The Business Scenario

The hypothetical scenario provided for this project focuses on the delay between a shipment taking place and its transportation invoice arriving. When invoices have not yet been received, a company may not have a complete view of its transportation expenses.

For this scenario, we selected e.l.f. Beauty as the example company and considered how its supply chain team could use shipment information to estimate costs before invoices arrive.

### Big Idea

A company can improve transportation cost forecasting by using shipment data to anticipate costs before invoices arrive, allowing it to make more proactive budgeting decisions.

### Three-Minute Story

The three-minute story introduces the hypothetical business challenge, explains why delayed transportation invoices can make budgeting more difficult, and describes how data analytics could help address the issue.

The story follows three main ideas:

1. **The problem:** Transportation invoices may arrive after shipments have already taken place, leaving some costs unaccounted for in the current spending picture.
2. **The analysis:** Shipment dates, invoice dates, transportation costs, carriers, regions, sites, and modes can be analyzed to identify patterns and estimate costs.
3. **The opportunity:** Combining actual invoiced costs, estimated costs for shipments without invoices, and future forecasts can give decision-makers a more complete view of transportation spending.

### Storyboard

The storyboard developed for Assignment 1 follows six stages:

1. **Identify the problem:** Introduce the hypothetical delay between shipment activity and invoice arrival.
2. **Explain why it matters:** Show how missing invoice information can affect the visibility of transportation spending and budgeting.
3. **Understand the available data:** Identify the shipment, invoice, cost, carrier, region, site, and transportation mode information available for analysis.
4. **Find patterns:** Explore invoice delays and differences in transportation spending.
5. **Forecast costs:** Use historical information to estimate costs for shipments that have not yet been invoiced and project future spending.
6. **Support decisions:** Present actual, estimated, and forecasted transportation costs in a way that helps decision-makers monitor spending.

![OM 621 Assignment 1 Storyboard](assignment-1/storyboard.png)

[View Revised Assignment 1 PDF](assignment-1/assignment_1_OM621_REV.pdf)

## Assignment 2: Python Data Analysis

### Overview

For Assignment 2, Python was used to explore the transportation dataset and identify patterns related to invoice delays and transportation spending. The analysis included data cleaning, exploratory data analysis, visualizations, and time-series exploration.

The dataset included information such as manufacturing site, transportation mode, region, destination, shipping date, invoice date, and invoice amount.

### Key Findings

The analysis produced several findings from the project dataset:

- The dataset contained approximately 208,799 records.
- The average invoice delay was approximately 20.64 days, while the median delay was 12 days.
- Invoice delays varied across transportation modes. Container-based modes generally had longer delays, while parcel modes had much shorter delays.
- Less than truckload and full truckload were among the most frequently represented transportation modes.
- Invoice amounts and invoice delays showed some relationship in the visualizations, but the data was widely dispersed. This suggests that delay alone does not explain transportation cost.
- Monthly transportation spending showed changes throughout the year, making historical spending patterns useful to explore when considering future costs.

These findings describe the dataset used for the course project. They should not be interpreted as verified information about e.l.f. Beauty's actual transportation operations.

### Python Notebook

The Python analysis and code are available here:

[View Assignment 2 Notebook](notebook/assignment_2.ipynb)

The final visualizations created for the analysis are stored in the `plots` folder.

## Assignment 3: Power BI Dashboard

### Overview

For Assignment 3, Power BI was used to build an interactive dashboard based on the transportation data. The dashboard presents the analysis in a format that makes it easier to explore transportation costs, compare invoice delays, and review historical spending and forecasts.

The dashboard includes four report pages.

### Dashboard Pages

**1. Overview**

The overview page provides a summary of transportation costs and average invoice delays by manufacturing site city. It also includes a comparison of invoice amounts by transportation mode and region, along with a year slicer.

**2. Delay Analysis**

This page focuses on invoice delays across transportation modes. It includes a comparison of delays by mode, histograms showing the distribution of delays, and slicers that allow users to filter the information by site, division, and year.

**3. Forecasting by Mode**

The forecasting page displays historical monthly invoice amounts and a 12-month forecast. Users can filter the information by manufacturing site, division, and transportation mode to explore different spending patterns.

**4. Data, Terms, and Definitions**

This page provides background information about the project, the data sources, and key terms used throughout the dashboard. It also includes contact information and can be accessed through the information buttons on the other report pages.

### Dashboard Screenshots

Below are screenshots of the four pages included in the completed Power BI dashboard.

**1. Overview**

![Power BI Overview](plots/pbi_overview.png)

**2. Delay Analysis**

![Power BI Delay Analysis](plots/pbi_delay_analysis.png)

**3. Forecasting by Mode**

![Power BI Forecasting](plots/pbi_forecasting.png)

**4. Data, Terms, and Definitions**

![Power BI Definitions](plots/pbi_definitions.png)

### Power BI File

The completed Power BI report is available here:

[View Power BI Dashboard File](pbi/OM621_assignment3.pbix)

Dashboard screenshots are included in the `plots` folder.

## Project Files and Organization

The repository is organized into folders to keep the project files easy to find.

- **data/** – Contains the datasets used for the Python analysis and Power BI dashboard.
- **notebook/** – Contains the Python notebook used for Assignment 2.
- **plots/** – Contains the final Python visualizations and Power BI dashboard screenshots.
- **pbi/** – Contains the completed Power BI report.
- **assignment-1/** – Contains the revised Assignment 1 PDF, storyboard image, and folder README.

## Overall Accomplishments

Throughout this project, we used Python and Power BI to explore a hypothetical transportation cost estimation and forecasting challenge. We practiced cleaning and analyzing data, creating visualizations, identifying patterns, and presenting findings through an interactive dashboard.

One of the main takeaways was the importance of looking beyond total transportation spending. Examining invoice delays, transportation modes, manufacturing sites, regions, and monthly trends can provide additional context about where costs come from and how they change over time.

The project also demonstrated how different analytics tools can work together. Python was useful for exploring the data and identifying patterns, while Power BI helped organize the findings into an interactive dashboard.

Although e.l.f. Beauty was selected as the example company for the course scenario, the project demonstrates analytical methods that could be applied to transportation cost management in a variety of organizations.

## References

e.l.f. Beauty, Inc. (2022). Quarterly report (Form 10-Q). U.S. Securities and Exchange Commission. https://www.sec.gov/Archives/edgar/data/1600033/000160003322000036/elf-20220630.htm

e.l.f. Beauty, Inc. (2026). Annual report (Form 10-K). U.S. Securities and Exchange Commission. https://investor.elfbeauty.com/stock-and-financial/latest-annual-report-and-proxy-statement

Microsoft. (2026, November 29). Create a card visual in Power BI. Microsoft Learn. https://learn.microsoft.com/en-us/power-bi/visuals/power-bi-visualization-card

OpenAI. (2026). ChatGPT (November 6 version) [Large language model]. https://chat.openai.com/
