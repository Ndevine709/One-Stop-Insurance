# One-Stop Insurance Company - QAP 4

A comprehensive insurance policy management system for the One-Stop Insurance Company, designed to calculate and manage customer insurance policies with various coverage options and payment plans.

## 📋 Project Overview

This Python application automates the process of creating and managing insurance policies for customers. It handles policy calculations, customer information management, and generates detailed insurance quotes with various coverage options.

## ✨ Features

- **Customer Information Management**: Collect and validate customer details including name, address, province, postal code, and phone number
- **Multi-Vehicle Insurance**: Support for insuring multiple vehicles with automatic discount calculations
- **Coverage Options**:
  - Extra Liability Coverage
  - Glass Coverage
  - Loaner Vehicle Coverage
- **Flexible Payment Plans**: Full payment, monthly payments, or down payment options
- **Previous Claims Tracking**: Record and display customer's previous insurance claims
- **Automatic Calculations**: Premium calculations, HST, and monthly payment computations
- **Data Persistence**: Save policy information to data files for record keeping
- **Input Validation**: Comprehensive validation for all user inputs

## 🏗️ Project Structure

```
QAP 4/
├── QAP4.py          # Main application file
├── Const.dat        # Configuration constants and policy number
├── Policy.dat       # Stored policy information
└── README.md        # This file
```

## 📊 Data Files

### Const.dat
Contains program constants and configuration:
- Policy number (auto-incremented)
- Basic premium amount
- Discount for additional cars
- Liability coverage cost
- Glass coverage cost
- Loaner vehicle cost
- HST rate
- Processing fee

### Policy.dat
Stores all policy information in CSV format:
- Policy number, customer details, coverage options, payment method, and calculated costs

## 🚀 Getting Started

### Prerequisites
- Python 3.x
- No additional packages required (uses only built-in libraries)

### Installation
1. Clone the repository:
   ```bash
   git clone https://github.com/Ndevine709/One-Stop-Insurance.git
   cd One-Stop-Insurance
   ```

2. Run the application:
   ```bash
   python QAP4.py
   ```

## 💻 Usage

1. **Launch the application** - Run `QAP4.py`
2. **Enter customer information** - Follow the prompts to input customer details
3. **Select coverage options** - Choose from extra liability, glass coverage, and loaner vehicle options
4. **Choose payment method** - Select full payment, monthly payments, or down payment
5. **Enter previous claims** - Optionally record customer's previous insurance claims
6. **Review quote** - The system displays a comprehensive insurance quote
7. **Save policy** - Policy information is automatically saved to `Policy.dat`

## 🔧 Configuration

The system uses `Const.dat` to store configuration values. Key constants include:
- **Basic Premium**: $869.00
- **Additional Car Discount**: 25%
- **HST Rate**: 15%
- **Processing Fee**: $39.99

## 📈 Calculations

The system automatically calculates:
- **Insurance Premium**: Base premium + additional vehicle costs
- **Extra Coverage Costs**: Liability, glass, and loaner vehicle costs
- **HST**: Harmonized Sales Tax on total premium
- **Monthly Payments**: 8-month payment plan with processing fee
- **Down Payment Adjustments**: Modified calculations for partial payments

## 🎯 Input Validation

The application includes comprehensive validation for:
- Province codes (must be valid Canadian province)
- Postal codes (6-character format)
- Phone numbers (10-digit format)
- Payment options (Full/Monthly/Down Pay)
- Coverage selections (Y/N responses)
- Previous claim information

## 📝 Output Format

The system generates a professional insurance quote displaying:
- Customer information and policy details
- Coverage selections and costs
- Premium breakdown and calculations
- Payment schedule and dates
- Previous claims summary

## 🔄 Data Persistence

- **Policy Information**: Automatically saved to `Policy.dat`
- **Configuration Updates**: Policy numbers and constants updated in `Const.dat`
- **Incremental Policy Numbers**: Each new policy gets a unique, sequential number

## 👨‍💻 Author

**Noah Devine** - SD12  
**Development Period**: July 16th - July 24th, 2024
