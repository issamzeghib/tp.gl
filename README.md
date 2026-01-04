# tp.gl
1.تحليل الكود:
-وجود كلاس واحد مسؤول عن كل العمليات bank system
-دالة عامة لانشاء الحسابات تحتوي على نوعين من الحسابات 
-دالة لعملية الايداع و اخرى لسحب 
-دالة لتحويل الرصيد من حساب الى حساب
-دالة لانشاء نسخة من حساب موجود
-دالة لعرض الحسابات الموجودة
2.المشاكل التصميمية:
-وجود كلاس واحد مسؤول عن كل الحسابات يسبب تضخم في الكود وصعوبة في التعديل
-صعوبة في اضافة صنف اخر من انواع الحسابات 
-ارسال الاشعارات بطريقة صعبة
-امكانية حدوث اخاء اثناء نسخ الحساب 
3.التصميم الجديد لنظام:
-استخدام بعض مبادى solid المدروسة 
1-مبدا (srp) بدل استخدام كلاس واحد مسؤول عن كل العمليات قسمنا النظام لعدت كلاسات
2-مبدى (ocp) النظام الان مفتوح لاضافة انواع اخرى من الحسابات

4.الانماط المستعملة:
-نمط Singleton:لتغليف كلاس البنك وضمان وجود نسخة واحدة طول ما البرنامج راهو يمشي
-نمط factory:لامكانية انشاء كلاسات اخرى فرعية لانواع حسابات من صنف الحساب
-نمط Command: لتحويل عمليات السحب ولايداع الى كلاس مستقل
-نمط Observer: لتسيير نظام الاشعارات وتبليغ المراقبين المسجلين عند حدوث ااي عملية
-نمط Prototype : لانشاء حسابات جديدة عن طريق النسخ دون استخدام النسخ اليدوي عن طريق نسخ المعلومات واحد وراء الاخر
الكود:



import java.util.*;

// ==========================================
// 1. نظام الإشعارات (Observer Pattern)
// ==========================================
interface NotificationObserver {
    void update(String message);
}

class SMSNotifier implements NotificationObserver {
    public void update(String message) { System.out.println("[إشعار SMS]: " + message); }
}

class EmailNotifier implements NotificationObserver {
    public void update(String message) { System.out.println("[إشعار Email]: " + message); }
}

// ==========================================
// 2. بنية الحسابات (Encapsulation & Prototype)
// ==========================================
abstract class Account {
    protected String owner;
    protected double balance;

    public Account(String owner, double balance) {
        this.owner = owner;
        this.balance = balance;
    }

    public abstract String getType();
    public abstract Account cloneAccount(); // ميزة التكرار

    // Getters & Setters
    public String getOwner() { return owner; }
    public double getBalance() { return balance; }
    public void setBalance(double b) { this.balance = b; }
}

class StandardAccount extends Account {
    public StandardAccount(String o, double b) { super(o, b); }
    public String getType() { return "STANDARD"; }
    public Account cloneAccount() { return new StandardAccount(owner + "_copy", balance); }
}

class PremiumAccount extends Account {
    public PremiumAccount(String o, double b) { super(o, b); }
    public String getType() { return "PREMIUM"; }
    public Account cloneAccount() { return new PremiumAccount(owner + "_copy", balance); }
}

// ==========================================
// 3. مصنع الحسابات (Factory Pattern)
// ==========================================
class AccountFactory {
    public static Account createAccount(String type, String owner, double balance) {
        if (type.equalsIgnoreCase("PREMIUM")) return new PremiumAccount(owner, balance);
        return new StandardAccount(owner, balance);
    }
}

// ==========================================
// 4. كلاسات العمليات المستقلة (Command Pattern)
// ==========================================
class WithdrawOperation {
    public void execute(Account acc, double amount, List<NotificationObserver> observers) {
        if (acc != null && acc.getBalance() >= amount) {
            acc.setBalance(acc.getBalance() - amount);
            observers.forEach(o -> o.update("سحب ناجح بمبلغ: " + amount + " من حساب " + acc.getOwner()));
        } else {
            System.out.println("[خطأ] رصيد غير كافٍ للسحب!");
        }
    }
}

class DepositOperation {
    public void execute(Account acc, double amount, List<NotificationObserver> observers) {
        if (acc != null) {
            acc.setBalance(acc.getBalance() + amount);
            observers.forEach(o -> o.update("إيداع ناجح بمبلغ: " + amount + " لحساب " + acc.getOwner()));
        }
    }
}

class TransferOperation {
    public void execute(Account from, Account to, double amount, List<NotificationObserver> observers) {
        if (from != null && to != null && from.getBalance() >= amount) {
            from.setBalance(from.getBalance() - amount);
            to.setBalance(to.getBalance() + amount);
            observers.forEach(o -> o.update("تحويل مبلغ " + amount + " من " + from.getOwner() + " إلى " + to.getOwner()));
        } else {
            System.out.println("[خطأ] فشل التحويل!");
        }
    }
}

// ==========================================
// 5. الكلاس الرئيسي (BankSystem - Singleton)
// ==========================================
public class BankSystem {
    private static BankSystem instance;
    private Map<String, Account> accounts = new HashMap<>();
    private List<NotificationObserver> observers = new ArrayList<>();

    // العمليات ككائنات مستقلة
    private WithdrawOperation withdrawOp = new WithdrawOperation();
    private DepositOperation depositOp = new DepositOperation();
    private TransferOperation transferOp = new TransferOperation();

    private BankSystem() {
        // تسجيل الإشعارات تلقائياً
        observers.add(new SMSNotifier());
        observers.add(new EmailNotifier());
    }

    public static synchronized BankSystem getInstance() {
        if (instance == null) instance = new BankSystem();
        return instance;
    }

    public void openAccount(String type, String owner, double balance) {
        Account acc = AccountFactory.createAccount(type, owner, balance);
        accounts.put(owner, acc);
        System.out.println("تم فتح حساب " + type + " للعميل " + owner);
    }

    public void withdraw(String owner, double amount) {
        withdrawOp.execute(accounts.get(owner), amount, observers);
    }

    public void deposit(String owner, double amount) {
        depositOp.execute(accounts.get(owner), amount, observers);
    }

    public void transfer(String from, String to, double amount) {
        transferOp.execute(accounts.get(from), accounts.get(to), amount, observers);
    }

    public void duplicateAccount(String owner) {
        Account original = accounts.get(owner);
        if (original != null) {
            Account copy = original.cloneAccount();
            accounts.put(copy.getOwner(), copy);
            System.out.println("تم تكرار الحساب: " + copy.getOwner());
        }
    }

    public void printAccounts() {
        System.out.println("\n--- قائمة الحسابات النهائية ---");
        accounts.values().forEach(a -> 
            System.out.println(a.getOwner() + " | " + a.getType() + " | الرصيد: " + a.getBalance()));
    }
}

// ==========================================
// 6. تجربة النظام (Main App)
// ==========================================
class MainApp {
    public static void main(String[] args) {
        BankSystem bank = BankSystem.getInstance();

        bank.openAccount("STANDARD", "Amine", 1000);
        bank.openAccount("PREMIUM", "Sara", 2000);

        bank.deposit("Amine", 500);
        bank.withdraw("Sara", 300);
        bank.transfer("Amine", "Sara", 200);
        
        bank.duplicateAccount("Sara");

        bank.printAccounts();
    }
}



