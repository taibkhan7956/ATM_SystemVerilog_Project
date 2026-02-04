# ATM_SystemVerilog_Project
Advanced ATM Machine RTL Design in SystemVerilog featuring PIN authentication, account lock after 3 wrong attempts, cash management, mini statement storage, and OOP-based testbench.
# ATM Machine Project (SystemVerilog)

This project is an **ATM Machine RTL Design** implemented in **SystemVerilog** using **FSM (Finite State Machine)**.
It supports multiple accounts, PIN authentication, account locking, mini statement storage, and ATM cash management.
A **SystemVerilog OOP (class-based) testbench** is also included for verification.

---

## Features
- Multiple users/accounts support
- PIN authentication system
- 3 wrong PIN attempts → account locked
- Withdraw / Deposit / Balance Check
- ATM cash limit handling
- Mini statement (last 5 transactions memory)
- FSM based design
- SystemVerilog OOP class-based testbench

---

## Block Diagram (High Level)

Inputs:
- clk, rst
- card_inserted
- acc_select
- entered_pin
- pin_submit
- withdraw_req, deposit_req, balance_req, exit_req
- amount

Outputs:
- pin_ok
- locked
- transaction_done
- insufficient_balance
- atm_cash_low
- balance
- atm_cash
- state_out

---

## Project Folder Structure

