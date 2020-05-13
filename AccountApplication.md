```
package com.wutos.ThinkData;

import java.util.Scanner;

public class AccountApplication {

    private static int baseBalance = 1000;
    private static String printContent = "";
    private static boolean isContinued = true;

    public static void main(String[] args) {
        while (isContinued) {
            showHelpInfo();
            Scanner scanner = new Scanner(System.in);
            int operateNum = scanner.nextInt();
            if (operateNum <= 0 || operateNum >= 5) {
                System.out.println("输入错误");
                continue;
            }
            switch (operateNum) {
                case 1:
                    System.out.println("--------当前收支明细--------");
                    System.out.println("收支\t账户余额\t\t收支金额\t\t说明\t");
                    System.out.println(printContent);
                    break;
                case 2:
                    int inMoney = scanner.nextInt();
                    scanner.nextLine();
                    String inMoneyNote = scanner.nextLine();
                    System.out.println("本次收入金额：" + inMoney);
                    System.out.println("本次收入说明：" + inMoneyNote);
                    baseBalance = baseBalance + inMoney;
                    printContent += "收入\t" + baseBalance + "\t\t" + inMoney + "\t\t" + inMoneyNote + "\n";
                    break;
                case 3:
                    int outMoney = scanner.nextInt();
                    scanner.nextLine();
                    String outMoneyNote = scanner.nextLine();
                    System.out.println("本次支出金额：" + outMoney);
                    System.out.println("本次支出说明：" + outMoneyNote);
                    baseBalance = baseBalance - outMoney;
                    printContent += "支出\t" + baseBalance + "\t\t" + outMoney + "\t\t" + outMoneyNote + "\n";
                    break;
                case 4:
                    System.out.println("是否确认退出（y/n）:");
                    scanner.nextLine();
                    String confirmInput = scanner.nextLine();
                    if (confirmInput.equals("y")) {
                        isContinued = false;
                        System.out.println("结束");
                    }
                    break;
                default:
                    break;
            }
        }
    }

    private static void showHelpInfo() {
        System.out.println("--------家庭收支记账软件--------");
        System.out.println("1、收支明细");
        System.out.println("2、登记收入");
        System.out.println("3、登记支出");
        System.out.println("4、退出");
        System.out.println("请选择1-4");
    }
}

```