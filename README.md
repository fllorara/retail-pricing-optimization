# Retail Product Strategy: Sales Performance, Pricing & Package Size

## Project Background

A retail merchandising and pricing team is evaluating its product assortment to better understand how **product performance, pricing, and package size** relate to sales. The goal is to identify which products drive revenue, how purchasing patterns differ across comparable products, and where the retailer may have opportunities to refine its assortment and pricing decisions.

The analysis uses dunnhumby's **Breakfast at the Frat** dataset, a classroom-oriented representation of grocery retail sales. It contains **524,950 product-store-week records across 79 stores, 58 products, and four categories** (pretzels, boxed cereal, frozen pizza, and mouthwash), spanning **156 weeks from January 2009 through December 2011**. The data includes sales, units sold, shelf and base prices, promotions, product attributes, and store characteristics.

### Key Areas of Analysis

Insights and recommendations will focus on three areas:

- **Product Portfolio Performance:** Evaluate revenue, units sold, sales trends, and the contribution of products, manufacturers, and categories
- **Pricing & Product Size Strategy:** Examine shelf prices, discounts, and package sizes to understand how price and size relate to sales performance within comparable product groups
- **Assortment & Promotional Opportunities:** Investigate underperforming products and differences across store segments, including how displays, features, and temporary price reductions are associated with sales

### Key Takeaways

1. [Main finding about product or category performance]
2. [Main finding about pricing or package size]
3. [Main finding about assortment or promotional opportunities]

### Project Resources

- [Interactive Tableau Dashboard](ADD_TABLEAU_LINK)
- [Data Cleaning & Methodology](ADD_METHODOLOGY_LINK)
- [Executive Presentation](ADD_PRESENTATION_LINK)

## Dataset & Methodology

The workbook contains three related data tables:

- **Transaction Data:** Weekly sales, units, visits, households, prices, and promotional indicators by product and store
- **Product Lookup:** Product descriptions, manufacturers, categories, subcategories, and package sizes
- **Store Lookup:** Store locations, sizes, and value segments (Value, Mainstream, and Upscale)

Transactions can be related to products using **UPC** and to stores using the transaction **STORE_NUM** and store lookup **STORE_ID** fields.

**Planned preparation:** Check missing or invalid values and unusually high units-per-visit or visits-per-household ratios; review discount calculations; and convert package sizes to comparable numerical units **within appropriate product groups**. Weight, volume, and item counts will remain separate rather than being combined into a single size measure.

## Analysis & Findings

### Which Products and Categories Drive Sales Performance?

[Tableau visualization]

[Explain which products, manufacturers, or categories contribute most to revenue and unit sales, how performance changes over time, and why the differences matter for the product assortment.]

### How Do Pricing and Package Size Relate to Sales?

[Tableau visualization]

[Compare selling prices, discounts, and price per comparable unit within product categories. Discuss whether particular package sizes or price ranges are associated with stronger sales performance.]

### Where Are the Opportunities to Improve Assortment and Promotions?

[Tableau visualization]

[Investigate underperforming products, promotional conditions, and differences across store value segments. Identify opportunities worth testing without assuming that observed relationships establish causation.]

## Recommendations

- **Product assortment:** [Recommendation based on product and category performance]
- **Pricing and package size:** [Recommendation based on within-category pricing and size comparisons]
- **Promotional strategy:** [Recommendation based on promotion and store-segment findings]

---

*Data source: dunnhumby, **Breakfast at the Frat: A Time Series Analysis**. This is a portfolio analysis using a teaching-oriented dataset; recommendations are exploratory and not claims about an identified retailer's decisions. The data does not include product costs, so profitability and margin-based conclusions are outside the scope of this analysis.*
