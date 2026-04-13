# Awesome 401(k) & IRA Retirement Contribution Limits [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated reference for 2026 retirement account contribution limits, Roth vs. Traditional decision frameworks, withdrawal mechanics, RMD formulas, and open-source tools for retirement projections. All limits sourced from IRS notices and Revenue Procedures.

**Last Updated:** April 2026 | **Authority:** IRS Notice 2025-81, Rev. Proc. 2025-38, IRC §§ 401, 408, 219

> **Disclaimer:** Contribution limits and tax rules change annually and depend on income, filing status, and employer plan terms. This reference is educational only. Consult a CPA, CFP®, or ERISA attorney for personalized retirement planning advice.

---

## Contents

- [2026 Contribution Limits Quick Reference](#2026-contribution-limits-quick-reference)
- [Workplace Plans: 401(k), 403(b), 457](#workplace-plans-401k-403b-457)
- [IRA: Traditional & Roth](#ira-traditional--roth)
- [HSA — The Triple Tax Advantage](#hsa--the-triple-tax-advantage)
- [Roth vs. Traditional Decision Framework](#roth-vs-traditional-decision-framework)
- [Income Phase-Outs & Eligibility](#income-phase-outs--eligibility)
- [Employer Match: True Return-on-Contribution](#employer-match-true-return-on-contribution)
- [Contribution Math & Python Formulas](#contribution-math--python-formulas)
- [Required Minimum Distributions (RMD)](#required-minimum-distributions-rmd)
- [Backdoor Roth & Mega Backdoor Roth](#backdoor-roth--mega-backdoor-roth)
- [Early Withdrawal Penalties & Exceptions](#early-withdrawal-penalties--exceptions)
- [Coordination of Multiple Accounts](#coordination-of-multiple-accounts)
- [Historical Limit Trends](#historical-limit-trends)
- [Official IRS Resources](#official-irs-resources)
- [Open-Source Retirement Libraries](#open-source-retirement-libraries)

---

## 2026 Contribution Limits Quick Reference

| Account | Under 50 | Age 50–59 & 64+ | Age 60–63 (SECURE 2.0) | Notes |
|---|---|---|---|---|
| **401(k) / 403(b) / 457(b) — Employee** | $23,500 | $31,000 | $34,750 | +$7,500 catch-up; age 60–63 gets enhanced catch-up of $11,250 |
| **401(k) — Total (incl. employer)** | $70,000 | $77,500 | $81,250 | §415 limit; includes match, profit share, after-tax |
| **SIMPLE IRA** | $16,500 | $20,000 | $20,000 | SIMPLE 401(k) same |
| **Traditional IRA / Roth IRA** | $7,000 | $8,000 | $8,000 | Combined limit across all IRAs |
| **SEP-IRA** | 25% of comp or $70,000 | — | — | Whichever is less; self-employed uses net SE income |
| **Solo 401(k) — Employee** | $23,500 | $31,000 | $34,750 | Same as regular 401k |
| **Solo 401(k) — Total** | $70,000 | $77,500 | $81,250 | §415 limit |
| **HSA — Individual** | $4,300 | $4,300 + $1,000 | — | HDHP required; over-55 catch-up |
| **HSA — Family** | $8,550 | $8,550 + $1,000 | — | |
| **Defined Benefit Plan** | $280,000 | — | — | Annual benefit limit |
| **FSA — Health** | $3,300 | — | — | Use-it-or-lose-it; $660 carryover |
| **Dependent Care FSA** | $5,000/household | — | — | |

> Source: IRS Notice 2025-81 (October 2025 COLA announcement); SECURE 2.0 Act (P.L. 117-328)

### 2026 SS Wage Base & Medicare

| Item | 2026 Amount |
|---|---|
| Social Security taxable wage base | $176,100 |
| Employee SS rate (up to wage base) | 6.2% |
| Medicare rate (all wages) | 1.45% |
| Additional Medicare tax | 0.9% on wages over $200,000 (single) / $250,000 (MFJ) |

---

## Workplace Plans: 401(k), 403(b), 457

### How the Employee Contribution Limit Works

The $23,500 limit applies to **employee elective deferrals** — the amount you choose to redirect from your paycheck into the 401(k). This is per-person, not per-employer (matters if you have two jobs with two 401(k) plans).

```python
def max_employee_contribution_2026(age: int) -> dict:
    """Calculate maximum employee 401(k)/403(b) contribution for 2026."""
    BASE_LIMIT = 23_500
    CATCHUP_STANDARD = 7_500        # Age 50–59 and 64+
    CATCHUP_ENHANCED = 11_250       # Age 60–63 (SECURE 2.0 §109)

    if age < 50:
        employee_max = BASE_LIMIT
        catchup_type = None
    elif 50 <= age <= 59:
        employee_max = BASE_LIMIT + CATCHUP_STANDARD
        catchup_type = "standard"
    elif 60 <= age <= 63:
        employee_max = BASE_LIMIT + CATCHUP_ENHANCED
        catchup_type = "enhanced (SECURE 2.0)"
    else:  # 64+
        employee_max = BASE_LIMIT + CATCHUP_STANDARD
        catchup_type = "standard"

    return {
        "age": age,
        "base_limit": BASE_LIMIT,
        "catchup_contribution": employee_max - BASE_LIMIT,
        "catchup_type": catchup_type,
        "total_employee_max": employee_max,
        "biweekly_to_max": round(employee_max / 26, 2),
        "monthly_to_max": round(employee_max / 12, 2),
    }

# Examples:
# Age 35 → $23,500 | $903.85/biweekly
# Age 52 → $31,000 | $1,192.31/biweekly
# Age 62 → $34,750 | $1,336.54/biweekly (SECURE 2.0 enhanced catch-up)
```

### §415 Total Contribution Limit ($70,000)

The $70,000 limit is the ceiling for ALL contributions to a single plan: employee deferrals + employer match + profit sharing + after-tax contributions. For high earners with generous employers:

```python
def section_415_headroom(
    salary: float,
    employee_deferral: float,
    employer_match_pct: float = 0.04,
    employer_match_cap_pct: float = 0.04,
) -> dict:
    """Calculate remaining §415 room for after-tax contributions (mega backdoor)."""
    SECTION_415_LIMIT_2026 = 70_000

    employer_match = min(salary * employer_match_pct,
                         salary * employer_match_cap_pct)
    total_so_far = employee_deferral + employer_match
    after_tax_room = max(0, SECTION_415_LIMIT_2026 - total_so_far)

    return {
        "employee_deferral": employee_deferral,
        "employer_match": round(employer_match, 2),
        "total_contributions": round(total_so_far, 2),
        "remaining_415_room": round(after_tax_room, 2),
        "mega_backdoor_available": after_tax_room > 0,
    }
```

---

## IRA: Traditional & Roth

### Contribution Rules

The $7,000 limit is shared across **all** your IRAs (Traditional + Roth combined). You cannot contribute $7,000 to a Traditional IRA AND $7,000 to a Roth IRA.

```python
def ira_max_contribution_2026(age: int) -> int:
    """Maximum combined IRA contribution for 2026."""
    return 8_000 if age >= 50 else 7_000
```

### Roth IRA Income Phase-Out (2026)

Roth IRA contributions phase out at higher incomes. The deductibility of Traditional IRA contributions phases out if you (or a spouse) have a workplace plan.

**Roth IRA Phase-Out Ranges (2026):**

| Filing Status | Phase-Out Begins | Phase-Out Ends | Above This = $0 Roth |
|---|---|---|---|
| Single / HOH | $150,000 | $165,000 | > $165,000 |
| Married Filing Jointly | $236,000 | $246,000 | > $246,000 |
| Married Filing Separately | $0 | $10,000 | > $10,000 |

```python
def roth_contribution_limit_2026(magi: float, filing_status: str, age: int) -> dict:
    """
    Calculate maximum allowable Roth IRA contribution given MAGI.
    Uses the phase-out formula from IRS Publication 590-A.
    """
    BASE_LIMIT = 8_000 if age >= 50 else 7_000

    phase_outs = {
        "single":             (150_000, 165_000),
        "head_of_household":  (150_000, 165_000),
        "married_jointly":    (236_000, 246_000),
        "married_separately": (0,       10_000),
    }

    low, high = phase_outs.get(filing_status, (150_000, 165_000))
    phase_out_range = high - low

    if magi <= low:
        allowed = BASE_LIMIT
    elif magi >= high:
        allowed = 0
    else:
        # Reduce proportionally; round down to nearest $10; minimum $200 if any
        reduction_ratio = (magi - low) / phase_out_range
        reduced = BASE_LIMIT * (1 - reduction_ratio)
        allowed = max(200, round(reduced / 10) * 10)
        if magi >= high:
            allowed = 0

    return {
        "magi":           magi,
        "filing_status":  filing_status,
        "age":            age,
        "base_limit":     BASE_LIMIT,
        "roth_limit":     allowed,
        "phase_out_pct":  round((BASE_LIMIT - allowed) / BASE_LIMIT * 100, 1) if BASE_LIMIT else 0,
        "backdoor_needed": allowed < BASE_LIMIT,
    }
```

**Traditional IRA Deductibility Phase-Out (2026):**

| Filing Status | Covered by Workplace Plan | Phase-Out Range |
|---|---|---|
| Single / HOH | Yes | $79,000 – $89,000 |
| MFJ — contributing spouse covered | Yes | $126,000 – $146,000 |
| MFJ — contributing spouse NOT covered, other spouse IS | N/A | $236,000 – $246,000 |
| MFJ / Single — neither covered | N/A | No phase-out (fully deductible) |

---

## HSA — The Triple Tax Advantage

An HSA paired with a High Deductible Health Plan (HDHP) provides three tax benefits unavailable from any other account:

1. **Contributions are pre-tax** (reduce federal income tax + FICA)
2. **Growth is tax-free** (dividends, interest, capital gains not taxed)
3. **Withdrawals are tax-free** for qualified medical expenses

### 2026 HDHP Minimum Thresholds

| Coverage | Minimum Deductible | Maximum OOP |
|---|---|---|
| Self-only | $1,650 | $8,300 |
| Family | $3,300 | $16,600 |

### HSA vs. 401(k) — Which to Fill First

```python
def contribution_priority(
    has_employer_match: bool,
    match_rate: float,
    marginal_federal_rate: float,
    state_rate: float,
    has_hdhp: bool,
) -> list[str]:
    """
    Evidence-based contribution order for maximizing after-tax wealth.
    Based on commonly cited financial planning framework.
    """
    steps = []

    if has_employer_match:
        effective_return = match_rate * 2  # 100% instant return on matched dollars
        steps.append(f"1. 401(k) up to employer match — {effective_return:.0%} instant return")

    if has_hdhp:
        fica_savings = 0.0765  # SS + Medicare employee share
        total_hsa_tax_rate = marginal_federal_rate + state_rate + fica_savings
        steps.append(
            f"2. Max HSA — saves {total_hsa_tax_rate:.1%} now, tax-free growth "
            f"and withdrawal (triple advantage)"
        )

    steps.append("3. Max Roth IRA — tax-free growth; most flexible for early retirement")
    steps.append("4. Max 401(k) to $23,500 — tax-deferred growth")
    steps.append("5. Taxable brokerage — no contribution limits, flexible withdrawal")

    return steps
```

---

## Roth vs. Traditional Decision Framework

The core question: **pay taxes now (Roth) or pay taxes later (Traditional)?**

### Break-Even Analysis

```python
def roth_vs_traditional_breakeven(
    contribution: float,
    current_marginal_rate: float,
    expected_retirement_rate: float,
    years_to_grow: int,
    annual_return: float = 0.07,
) -> dict:
    """
    Compare after-tax wealth at retirement between Roth and Traditional.
    Assumes same pre-tax contribution amount and account grows at same rate.

    Roth: contribute after-tax dollars, grow tax-free, withdraw tax-free
    Traditional: contribute pre-tax, grow tax-deferred, pay tax on withdrawal
    """
    import math

    growth_factor = (1 + annual_return) ** years_to_grow

    # Roth: pay taxes now, full growth tax-free
    roth_after_tax_contribution = contribution * (1 - current_marginal_rate)
    roth_at_retirement = roth_after_tax_contribution * growth_factor
    roth_net_withdrawal = roth_at_retirement  # No tax on qualified Roth distributions

    # Traditional: deduct now, taxed on full withdrawal
    trad_contribution = contribution  # Full pre-tax amount invested
    trad_at_retirement = trad_contribution * growth_factor
    trad_net_withdrawal = trad_at_retirement * (1 - expected_retirement_rate)

    return {
        "contribution":             contribution,
        "roth_after_tax_invested":  round(roth_after_tax_contribution, 2),
        "roth_value_at_retirement": round(roth_at_retirement, 2),
        "trad_value_at_retirement": round(trad_at_retirement, 2),
        "roth_net_withdrawal":      round(roth_net_withdrawal, 2),
        "trad_net_withdrawal":      round(trad_net_withdrawal, 2),
        "roth_advantage":           round(roth_net_withdrawal - trad_net_withdrawal, 2),
        "roth_wins_if":             "retirement rate > current rate",
        "trad_wins_if":             "retirement rate < current rate",
        "breakeven_retirement_rate": round(current_marginal_rate, 4),
    }

# Rule of thumb:
# Current rate 22% or below AND long time horizon → lean Roth
# Current rate 32%+ AND expecting lower retirement income → lean Traditional
# Uncertainty → split (contribute to both via employer plan + backdoor Roth)
```

### Decision Matrix

| Current Rate | Expected Retirement Rate | Recommendation |
|---|---|---|
| 10% | Any | Roth (low rate, pay it now) |
| 12% | Any | Roth |
| 22% | < 22% | Traditional or split |
| 22% | > 22% | Roth |
| 24% | < 22% | Traditional |
| 24% | ≈ 24% | Split or Traditional |
| 32%+ | < 24% | Traditional |
| 37% | Any realistic | Traditional |

> Effective vs. marginal: Retirement income is taxed at effective rates (typically lower than marginal). A retiree with $80,000 taxable income pays an effective federal rate of ~13%, even though the marginal rate is 22%.

---

## Income Phase-Outs & Eligibility

### Summary Table (2026)

| Benefit | Filing Status | Phase-Out Low | Phase-Out High |
|---|---|---|---|
| Roth IRA contribution | Single | $150,000 | $165,000 |
| Roth IRA contribution | MFJ | $236,000 | $246,000 |
| Traditional IRA deduction (covered) | Single | $79,000 | $89,000 |
| Traditional IRA deduction (covered) | MFJ | $126,000 | $146,000 |
| Saver's Credit (50% rate) | Single | $0 | $23,000 |
| Saver's Credit (20% rate) | Single | $23,000 | $25,000 |
| Saver's Credit (10% rate) | Single | $25,000 | $38,250 |
| Saver's Credit — cutoff | Single | — | $38,250 |
| Saver's Credit — cutoff | MFJ | — | $76,500 |

---

## Employer Match: True Return-on-Contribution

The employer match is the highest guaranteed return available in personal finance. Calculating its true value:

```python
def employer_match_value(
    salary: float,
    employee_contribution_rate: float,
    match_rate: float,
    match_cap_rate: float,
    vesting_schedule: str = "immediate",
    years_to_vested: int = 0,
) -> dict:
    """
    Calculate the true economic value of an employer match.

    match_rate: employer contributes X cents per dollar of employee contribution
    match_cap_rate: employer match applies up to this % of salary

    Example: 50% match up to 6% of salary → match_rate=0.5, match_cap_rate=0.06
    """
    eligible_contribution = min(salary * employee_contribution_rate,
                                 salary * match_cap_rate)
    employer_dollars = eligible_contribution * match_rate

    # Immediate ROI on matched dollars
    roi_on_matched_dollars = match_rate  # 50% match = 50% instant return
    roi_on_total_contribution = employer_dollars / (salary * employee_contribution_rate) if employee_contribution_rate > 0 else 0

    return {
        "annual_salary":            salary,
        "employee_contribution":    round(salary * employee_contribution_rate, 2),
        "employer_match":           round(employer_dollars, 2),
        "total_annual_to_401k":     round(salary * employee_contribution_rate + employer_dollars, 2),
        "match_as_pct_of_salary":   round(employer_dollars / salary * 100, 2),
        "immediate_roi":            f"{roi_on_matched_dollars:.0%} on matched dollars",
        "effective_contribution_roi": f"{roi_on_total_contribution:.1%} total",
        "vesting":                  vesting_schedule,
        "note": "Never leave unmatched dollars on the table — it is a 50-100% guaranteed return",
    }
```

---

## Contribution Math & Python Formulas

### How Much to Contribute to Max Out By Year-End

```python
def contributions_needed_to_max(
    current_ytd_contributions: float,
    remaining_pay_periods: int,
    age: int,
) -> dict:
    """Calculate per-period contribution to max out 401(k) by year-end."""
    annual_max = max_employee_contribution_2026(age)["total_employee_max"]
    remaining = max(0, annual_max - current_ytd_contributions)
    per_period = remaining / remaining_pay_periods if remaining_pay_periods > 0 else 0

    return {
        "annual_limit":              annual_max,
        "ytd_contributions":         current_ytd_contributions,
        "remaining_to_max":          round(remaining, 2),
        "remaining_pay_periods":     remaining_pay_periods,
        "per_period_needed":         round(per_period, 2),
    }

# Example: September 1st, contributed $14,000 YTD, biweekly pay (17 periods left)
# remaining = $23,500 - $14,000 = $9,500
# per period = $9,500 / 17 = $558.82/biweekly
```

### True Tax Savings from Maxing 401(k)

```python
def tax_savings_from_401k(
    annual_contribution: float,
    marginal_federal_rate: float,
    state_rate: float,
) -> dict:
    """
    Calculate actual tax savings from Traditional 401(k) contribution.
    Note: 401(k) reduces federal and state income tax but NOT FICA.
    """
    federal_savings = annual_contribution * marginal_federal_rate
    state_savings   = annual_contribution * state_rate
    total_savings   = federal_savings + state_savings

    # Net cost to take-home pay (after tax savings)
    net_reduction_in_take_home = annual_contribution - total_savings

    return {
        "contribution":             annual_contribution,
        "federal_tax_savings":      round(federal_savings, 2),
        "state_tax_savings":        round(state_savings, 2),
        "total_tax_savings":        round(total_savings, 2),
        "net_take_home_reduction":  round(net_reduction_in_take_home, 2),
        "effective_discount_rate":  f"{total_savings/annual_contribution:.1%}",
    }

# Example: $23,500 contribution, 22% federal, 5% state
# Tax savings = $23,500 × 27% = $6,345
# Paycheck only reduced by $23,500 - $6,345 = $17,155 for the year
```

---

## Required Minimum Distributions (RMD)

Starting at age **73** (SECURE 2.0 raised from 72), Traditional IRA and pre-tax 401(k) owners must take annual RMDs. Roth IRAs are exempt from RMDs during the original owner's lifetime.

```python
def calculate_rmd_2026(
    account_balance_dec31_prior_year: float,
    age_during_rmd_year: int,
    account_type: str = "traditional_ira",
) -> dict:
    """
    Calculate Required Minimum Distribution using IRS Uniform Lifetime Table
    (IRS Publication 590-B, Appendix B, Table III).

    Args:
        account_balance_dec31_prior_year: Fair market value of account on December 31
                                           of the prior year
        age_during_rmd_year: Your age as of December 31 of the RMD year
        account_type: "traditional_ira" | "inherited_ira" | "401k"
    """
    # IRS Uniform Lifetime Table (Table III) — distribution periods
    # Used when spouse is not sole beneficiary, or spouse is not > 10 years younger
    UNIFORM_LIFETIME_TABLE = {
        72: 27.4, 73: 26.5, 74: 25.5, 75: 24.6, 76: 23.7, 77: 22.9,
        78: 22.0, 79: 21.1, 80: 20.2, 81: 19.4, 82: 18.5, 83: 17.7,
        84: 16.8, 85: 16.0, 86: 15.2, 87: 14.4, 88: 13.7, 89: 12.9,
        90: 12.2, 91: 11.5, 92: 10.8, 93: 10.1, 94: 9.5, 95: 8.9,
        96: 8.4, 97: 7.8, 98: 7.3, 99: 6.8, 100: 6.4,
    }

    if age_during_rmd_year < 73:
        return {"rmd_required": False, "note": "RMD not required until age 73"}

    distribution_period = UNIFORM_LIFETIME_TABLE.get(age_during_rmd_year, 5.0)
    rmd_amount = account_balance_dec31_prior_year / distribution_period

    # Penalty for missed RMD: 25% excise tax (reduced to 10% if corrected within 2 years)
    penalty_if_missed = rmd_amount * 0.25

    return {
        "rmd_required": True,
        "account_balance": account_balance_dec31_prior_year,
        "age":             age_during_rmd_year,
        "distribution_period": distribution_period,
        "rmd_amount":      round(rmd_amount, 2),
        "monthly_rmd":     round(rmd_amount / 12, 2),
        "penalty_if_missed": round(penalty_if_missed, 2),
        "deadline":        "December 31 (April 1 allowed only for first RMD year)",
    }

# Example: $800,000 balance, age 75
# distribution_period = 24.6
# RMD = $800,000 / 24.6 = $32,520/year
```

---

## Backdoor Roth & Mega Backdoor Roth

### Backdoor Roth IRA

For high earners above the Roth IRA income limit ($165,000 single, $246,000 MFJ in 2026):

1. Contribute $7,000 to a **non-deductible Traditional IRA** (no income limit on contributions, only deductibility)
2. Wait (even a few days is typically fine)
3. Convert the Traditional IRA to Roth IRA — no tax owed if no pre-existing pre-tax IRA balance

> **Pro-rata rule:** If you have other pre-tax IRA balances (rollover IRA, SEP-IRA), the conversion is prorated and partially taxable. Resolve by rolling pre-tax IRA into a current employer 401(k) if accepted.

### Mega Backdoor Roth

Requires a 401(k) plan with two features: (1) **after-tax contributions** allowed and (2) **in-service withdrawals** or **in-plan Roth conversions** allowed.

```python
def mega_backdoor_roth_capacity(
    salary: float,
    employee_deferral: float,
    employer_match: float,
    employer_profit_share: float = 0,
) -> dict:
    """Calculate maximum mega backdoor Roth contribution."""
    SECTION_415_LIMIT = 70_000

    total_tax_advantaged = employee_deferral + employer_match + employer_profit_share
    after_tax_room = max(0, SECTION_415_LIMIT - total_tax_advantaged)

    return {
        "section_415_limit":    SECTION_415_LIMIT,
        "employee_deferral":    employee_deferral,
        "employer_contributions": employer_match + employer_profit_share,
        "total_so_far":         total_tax_advantaged,
        "mega_backdoor_capacity": after_tax_room,
        "note": "After-tax contributions must be converted to Roth to avoid tax on growth",
    }
```

---

## Early Withdrawal Penalties & Exceptions

The default 10% early withdrawal penalty applies to distributions before age 59½.

### Penalty Exceptions (IRC § 72(t))

| Exception | Applies To | Notes |
|---|---|---|
| Substantially Equal Periodic Payments (SEPP/72t) | IRA + 401k | Must continue for 5 years OR until 59½, whichever is longer |
| Separation from service at 55+ | 401k only | Not IRAs; must leave employer in or after age 55 year |
| Total disability | Both | Must be total and permanent |
| Death | Both | Beneficiary distributions |
| Qualified higher education expenses | IRA only | Not 401k |
| First home purchase | IRA only | $10,000 lifetime limit |
| Health insurance premiums (unemployed) | IRA only | After 12+ weeks of unemployment compensation |
| Unreimbursed medical expenses > 7.5% AGI | Both | |
| Qualified reservist distribution | Both | Called to active duty > 179 days |
| Roth IRA contributions (not earnings) | Roth IRA | Contributions always penalty-free; earnings subject to rules |

---

## Coordination of Multiple Accounts

### Contribution Limit Aggregation Rules

| Accounts Sharing a Limit | Shared Limit |
|---|---|
| All Traditional + Roth IRAs | $7,000 ($8,000 age 50+) |
| Multiple 401(k) plans at different employers | $23,500 employee deferral total |
| 401(k) + 403(b) at same employer | Single $23,500 limit |
| 457(b) government plan | Separate $23,500 — does NOT share with 401k |
| SEP-IRA + Traditional IRA | IRA limit separate from SEP; SEP uses 25%/$70,000 |

### Optimal Account Ordering for Tax Diversification

```
Pre-tax (Traditional 401k, Trad IRA, SEP-IRA):
  → Grow tax-deferred; taxed as ordinary income at withdrawal
  → Best when current rate > expected retirement rate

Tax-free (Roth 401k, Roth IRA):
  → Grow tax-free; no RMDs (Roth IRA); flexible withdrawal ordering
  → Best when current rate < expected retirement rate

Taxable brokerage:
  → Most flexible; long-term capital gains rates (0/15/20%)
  → Use for early retirement bridge before 59½
  → Tax-loss harvesting available
```

For modeling how different contribution amounts affect your long-term take-home pay and retirement projections, [TaxLogic's 401(k) Contribution Calculator](https://taxlogic.cc/tools/finance/401k-contribution-calculator) shows the paycheck impact and tax savings of traditional vs. Roth contributions side-by-side.

---

## Historical Limit Trends

| Year | 401(k) Employee Limit | IRA Limit | SS Wage Base |
|---|---|---|---|
| 2020 | $19,500 | $6,000 | $137,700 |
| 2021 | $19,500 | $6,000 | $142,800 |
| 2022 | $20,500 | $6,000 | $147,000 |
| 2023 | $22,500 | $6,500 | $160,200 |
| 2024 | $23,000 | $7,000 | $168,600 |
| 2025 | $23,500 | $7,000 | $176,100 |
| 2026 | $23,500 | $7,000 | $176,100 |

> COLA adjustments are made in $500 increments per IRC § 415(d). When inflation is moderate, limits may hold flat for multiple years.

---

## Official IRS Resources

| Resource | Description |
|---|---|
| [IRS Notice 2025-81](https://www.irs.gov/pub/irs-drop/n-25-81.pdf) | 2026 retirement plan contribution limit COLA announcement |
| [Publication 590-A](https://www.irs.gov/publications/p590a) | Contributions to Individual Retirement Arrangements |
| [Publication 590-B](https://www.irs.gov/publications/p590b) | Distributions from IRAs (includes RMD tables) |
| [Publication 560](https://www.irs.gov/publications/p560) | Retirement Plans for Small Business (SEP, SIMPLE, 401k) |
| [Form 5500](https://www.irs.gov/forms-pubs/about-form-5500) | Annual report filed by employer plan administrators |
| [IRS Retirement Plans FAQs](https://www.irs.gov/retirement-plans/retirement-plans-faqs) | Common questions on 401k, IRA, RMDs |

---

## Open-Source Retirement Libraries

| Project | Language | Description |
|---|---|---|
| [cFIREsim](https://github.com/cfiresim/cFIREsim) | JavaScript | Monte Carlo retirement simulation; widely used FIRE tool |
| [FIRECalc](https://www.firecalc.com/) | Web | Historical sequence-of-returns retirement calculator |
| [PolicyEngine-US](https://github.com/PolicyEngine/policyengine-us) | Python | Full tax-benefit microsimulation including retirement accounts |
| [Bogleheads Calculators](https://www.bogleheads.org/wiki/Tools_and_calculators) | Various | Community-maintained retirement planning tools |

---

**GitHub Topics:** `401k`, `ira`, `roth`, `retirement`, `contribution-limits`, `rmd`, `personal-finance`, `irs`, `python`, `secure-act`
