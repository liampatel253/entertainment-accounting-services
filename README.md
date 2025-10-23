# Entertainment Accounting Services

Smart contract system that enables comprehensive financial management for entertainment production companies. Handles production budgeting, residual calculations for talent, audit coordination, and tax preparation in a unified platform.

## Technical Notes

The contract maintains four separate data structures: productions for budget tracking, residuals for talent compensation with payment periods, audit-records for compliance verification, and tax-filings for annual reporting. This separation allows independent workflows while maintaining referential integrity through production IDs.

Residue payments track both total amounts and payment periods, which is crucial for entertainment accounting where talent may receive ongoing payments based on distribution windows. Budget enforcement happens at the contract level with assertions preventing overspending.

## Key Operations

- Create-production initializes budget-tracked projects
- Record-expense with automatic budget validation
- Setup-residual and pay-residual for talent compensation workflows
- Tax filing functions capture revenue, deductions, and liability calculations
