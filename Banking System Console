
import java.util.*;

// BankAccount class represents an individual bank account
class BankAccount {

    // Private variables to protect account information (Encapsulation)
    private String name;
    private int accountNumber;
    private double balance;

    // Stores all deposit and withdrawal transactions
    private ArrayList<String> transactions;

    // Constructor to initialize a new bank account
    BankAccount(String name, int accountNumber, double balance) {
        this.name = name;
        this.accountNumber = accountNumber;
        this.balance = balance;

        // Create an empty transaction history
        transactions = new ArrayList<>();

        // Record the initial deposit
        transactions.add("Account created with Rs." + balance);
    }

    // Returns the account number
    public int getAccountNumber() {
        return accountNumber;
    }

    // Returns the account holder's name
    public String getName() {
        return name;
    }

    // Returns the current account balance
    public double getBalance() {
        return balance;
    }

    // Method to deposit money into the account
    public void deposit(double amount) {

        // Check whether the deposit amount is valid
        if (amount > 0) {
            balance += amount;

            // Record the deposit transaction
            transactions.add("Deposited: Rs." + amount);

            System.out.println("Deposit successful!");
        } else {
            System.out.println("Invalid amount!");
        }
    }

    // Method to withdraw money from the account
    public void withdraw(double amount) {

        // Validate the withdrawal amount
        if (amount <= 0) {
            System.out.println("Enter a valid amount!");
        }

        // Check whether sufficient balance is available
        else if (amount > balance) {
            System.out.println("Insufficient balance!");
        }

        // Deduct money when the withdrawal is valid
        else {
            balance -= amount;

            // Record the withdrawal transaction
            transactions.add("Withdrawn: Rs." + amount);

            System.out.println("Withdrawal successful!");
        }
    }

    // Displays the complete transaction history
    public void showTransactions() {
        System.out.println("\nTransaction History:");

        // Loop through all stored transactions
        for (String transaction : transactions) {
            System.out.println(transaction);
        }
    }
}

// Main class of the Banking System application
public class BankingSystem {

    // Scanner is used to accept user input
    static Scanner sc = new Scanner(System.in);

    // HashMap stores account numbers and their corresponding accounts
    static HashMap<Integer, BankAccount> accounts = new HashMap<>();

    // Generates unique account numbers
    static int nextAccountNumber = 1001;

    // Main method: program execution starts here
    public static void main(String[] args) {

        // Display the main menu repeatedly
        while (true) {
            System.out.println("\n===== BANKING SYSTEM =====");
            System.out.println("1. Create Account");
            System.out.println("2. Login");
            System.out.println("3. Exit");
            System.out.print("Enter choice: ");

            int choice = sc.nextInt();
            sc.nextLine();

            // Perform the operation selected by the user
            switch (choice) {

                case 1:
                    createAccount();
                    break;

                case 2:
                    login();
                    break;

                case 3:
                    System.out.println(
                        "Thank you for using our bank!"
                    );
                    return;

                default:
                    System.out.println("Invalid choice!");
            }
        }
    }

    // Method to create a new bank account
    static void createAccount() {

        System.out.print("Enter account holder name: ");
        String name = sc.nextLine();

        System.out.print("Enter initial deposit: ");
        double amount = sc.nextDouble();

        // Prevent negative initial deposits
        if (amount < 0) {
            System.out.println("Invalid deposit!");
            return;
        }

        // Generate a new account number
        int accountNumber = nextAccountNumber++;

        // Create a new BankAccount object
        BankAccount account =
            new BankAccount(name, accountNumber, amount);

        // Store the account in the HashMap
        accounts.put(accountNumber, account);

        System.out.println("Account created successfully!");
        System.out.println(
            "Your account number: " + accountNumber
        );
    }

    // Method to login using the account number
    static void login() {

        System.out.print("Enter account number: ");
        int number = sc.nextInt();

        // Retrieve the account from the HashMap
        BankAccount account = accounts.get(number);

        // Check whether the account exists
        if (account == null) {
            System.out.println("Account not found!");
            return;
        }

        System.out.println("Welcome, " + account.getName());

        // Display account operations after successful lookup
        while (true) {

            System.out.println("\n===== ACCOUNT MENU =====");
            System.out.println("1. Check Balance");
            System.out.println("2. Deposit");
            System.out.println("3. Withdraw");
            System.out.println("4. Transaction History");
            System.out.println("5. Logout");
            System.out.print("Enter choice: ");

            int choice = sc.nextInt();

            // Execute the selected banking operation
            switch (choice) {

                case 1:
                    System.out.println(
                        "Balance: Rs." + account.getBalance()
                    );
                    break;

                case 2:
                    System.out.print("Enter amount: ");
                    account.deposit(sc.nextDouble());
                    break;

                case 3:
                    System.out.print("Enter amount: ");
                    account.withdraw(sc.nextDouble());
                    break;

                case 4:
                    account.showTransactions();
                    break;

                case 5:
                    System.out.println("Logged out successfully!");
                    return;

                default:
                    System.out.println("Invalid choice!");
            }
        }
    }
}
