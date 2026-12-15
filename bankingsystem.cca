import java.util.*;

// custom exception for low balance
class InsufficientBalanceException extends Exception {
    InsufficientBalanceException(String msg) {
        super(msg);
    }
}

interface Interest {
    double calculateInterest();
}

class Transaction {
    static int count = 100;
    int id;
    String type;
    double amount;
    double balance;

    Transaction(String type, double amount, double balance) {
        count++;
        this.id = count;
        this.type = type;
        this.amount = amount;
        this.balance = balance;
    }

    void show() {
        System.out.println(id + "\t" + type + "\t\t" + amount + "\t\t" + balance);
    }
}

abstract class Account {
    private int accNo;
    private String name;
    protected double balance;
    ArrayList<Transaction> history = new ArrayList<>();

    Account(int accNo, String name, double balance) {
        this.accNo = accNo;
        this.name = name;
        this.balance = balance;
        history.add(new Transaction("Opening", balance, balance));
    }

    int getAccNo() {
        return accNo;
    }

    String getName() {
        return name;
    }

    double getBalance() {
        return balance;
    }

    void deposit(double amt) {
        if (amt <= 0) {
            System.out.println("Invalid amount");
            return;
        }
        balance = balance + amt;
        history.add(new Transaction("Deposit", amt, balance));
        System.out.println("Amount deposited. Balance = " + balance);
    }

    // overloading - deposit with a message
    void deposit(double amt, String msg) {
        balance = balance + amt;
        history.add(new Transaction(msg, amt, balance));
    }

    abstract void withdraw(double amt) throws InsufficientBalanceException;

    abstract String getType();

    void display() {
        System.out.println("Account No : " + accNo);
        System.out.println("Name       : " + name);
        System.out.println("Type       : " + getType());
        System.out.println("Balance    : " + balance);
    }

    void showHistory() {
        System.out.println("ID\tType\t\tAmount\t\tBalance");
        for (Transaction t : history) {
            t.show();
        }
    }
}
