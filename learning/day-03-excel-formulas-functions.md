# Day 3 — Excel Formulas & Functions

## Overview

Completed the Excel Easy **Formulas and Functions** chapter. This lesson introduced how Excel performs calculations, how formulas use cell references, how functions use arguments, and how formulas can be copied across a dataset.

The focus was on understanding the logic behind Excel calculations so I can use formulas as a practical data-analysis tool rather than only memorizing functions.

## 📚 Topics Learned

- What an Excel formula is
- What an Excel function is
- Difference between formulas and functions
- Entering formulas with `=`
- Using cell references in formulas
- Editing formulas using the Formula Bar
- Automatic recalculation when source values change
- Operator precedence
- Parentheses in calculations
- Multiplication and division precedence
- Addition and subtraction precedence
- Copying and pasting formulas
- Dragging formulas using the fill handle
- Automatic adjustment of cell references when formulas are copied
- Function structure and arguments
- Using the Insert Function feature
- Selecting function categories
- Using `COUNTIF` with a criteria
- Selecting a range as a function argument
- Percentage calculations
- Business calculation examples such as discounts

## 🎯 Learning Outcomes

After completing this lesson, I can:

- Create Excel formulas using the `=` sign.
- Build calculations using cell references instead of hard-coded values.
- Edit formulas using the Formula Bar.
- Understand how Excel recalculates formulas when source data changes.
- Apply the correct order of operations when building calculations.
- Use parentheses to control calculation order.
- Copy formulas across rows or columns and understand how cell references adjust.
- Understand the structure of a function: function name + arguments.
- Use the Insert Function tool to find and configure functions.
- Use `COUNTIF` to count cells that meet a specified condition.
- Select ranges as function inputs.
- Build percentage and pricing calculations.
- Translate simple business questions into reusable Excel calculations.

## 🧠 Formula vs Function

### Formula

A formula is an expression created to calculate a result.

Example:

```excel
=A1+A2
```

If:

- A1 = 2
- A2 = 3

The result is:

`5`

### Function

A function is a predefined calculation built into Excel.

Example:

```excel
=SUM(A1:A2)
```

The function name is `SUM`, and `A1:A2` is the argument supplied to the function.

### Key Difference

> **Formula = a calculation/expression you create.**  
> **Function = a predefined calculation provided by Excel.**

Functions can also be used inside larger formulas.

## ➕ Entering a Formula

Excel formulas begin with:

```text
=
```

Example:

```excel
=A1+A2
```

Excel evaluates the formula and displays the result in the cell.

Using cell references makes the calculation dynamic. If A1 or A2 changes, Excel automatically recalculates the result.

## 📝 Editing a Formula

When a formula cell is selected, the Formula Bar displays the formula.

A formula can be edited directly in the Formula Bar and then confirmed with Enter.

This is useful when correcting or modifying calculations without rebuilding the entire worksheet.

## 🔢 Operator Precedence

Excel follows an order when evaluating calculations.

The important sequence covered in this lesson is:

1. Parentheses
2. Multiplication and division
3. Addition and subtraction

For example:

```excel
=A1*A2+A3
```

Excel first calculates:

```text
A1*A2
```

and then adds A3.

If parentheses are used:

```excel
=A1*(A2+A3)
```

Excel calculates:

```text
A2+A3
```

first and then multiplies the result by A1.

### Data Analyst Importance

Understanding calculation order helps prevent incorrect business metrics and ensures formulas produce the intended result.

## 📋 Copying and Pasting Formulas

When a formula is copied to another cell, Excel automatically adjusts relative cell references.

For example:

```excel
=A1+A2
```

copied one column to the right becomes:

```excel
=B1+B2
```

This allows the same calculation logic to be applied across many records or columns without manually rewriting each formula.

The fill handle can also be dragged to copy a formula.

## 🧩 Functions and Arguments

Functions follow a structure such as:

```excel
=SUM(A1:A4)
```

Where:

- `SUM` = function name
- `A1:A4` = argument/input

The argument tells Excel what data the function should operate on.

## 🔎 COUNTIF

I learned how `COUNTIF` can count cells that meet a condition.

Example:

```excel
=COUNTIF(A1:C2,">5")
```

This counts the cells in the specified range whose values are greater than 5.

This introduces an important analytical concept:

> **Counting records based on a business condition.**

## 💼 Data Analyst Application

Formulas and functions are fundamental to Excel-based analysis and reporting.

A Data Analyst can use them to:

- Calculate KPIs
- Calculate totals and averages
- Count records based on conditions
- Calculate percentages
- Calculate discounts and price changes
- Create calculated fields
- Apply the same calculation across thousands of records
- Build dynamic reports
- Validate data
- Prepare metrics for dashboards

The most important skill is understanding the **business question first** and then selecting the appropriate calculation.

## 🧪 Practical Business Example — Percentage Discount

Suppose:

- Original price = `$80`
- Discounted price = `$60`

The proportion of the original price still being paid is:

```excel
=60/80
```

Result:

`75%`

The percentage discount is:

```excel
=1-(60/80)
```

Result:

`25%`

This demonstrates how Excel can convert a simple business question into a repeatable calculation.

## 📊 Analyst Skill Developed

**Excel Formula Building & Business Calculations**

This lesson strengthened my ability to:

- Translate business logic into Excel formulas.
- Use cell references and ranges.
- Build reusable calculations.
- Apply conditional functions.
- Understand calculation order.
- Replicate calculations efficiently across datasets.

## 🔥 What I Can Do Now

After this lesson, I can take a basic business calculation and structure it in Excel instead of calculating it manually.

For example:

**Business Question:**

> What percentage discount was given to a customer?

**Excel Logic:**

```excel
=1-(Discounted_Price/Original_Price)
```

This same way of thinking will be used later for:

- Revenue analysis
- Profit calculations
- Variance analysis
- KPI calculations
- Performance reporting
- Data validation

## 🧠 Key Takeaways

1. Excel formulas begin with `=`.
2. Cell references make calculations dynamic.
3. Excel automatically recalculates formulas when source data changes.
4. Parentheses can control calculation order.
5. Multiplication/division are evaluated before addition/subtraction.
6. Copying formulas can automatically adjust relative references.
7. Functions are predefined calculations.
8. Function arguments provide the data or criteria the function uses.
9. `COUNTIF` can count values based on a condition.
10. Formula skills are the foundation for Excel-based data analysis and reporting.

## 🔗 Learning Resource

[Excel Easy — Formulas and Functions in Excel](https://www.excel-easy.com/introduction/formulas-functions.html)

## 📈 Progress

**Excel Learning:** Day 3 completed

**Skill Area:** Excel Formulas & Functions

**Current Level:** Building analytical foundation

**Next:** Continue with the next Excel topic and apply formulas to increasingly realistic datasets.

## ✅ Status

**Completed**
