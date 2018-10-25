/**
 * 
 */
package hcmute.duy;

import java.util.ArrayList;
import java.util.List;
import java.util.Scanner;

/**
 * @author duytl.xr
 *
 */
public class XuLy {

    /**
     * @param args
     */
    public static void main(String[] args) {
        // TODO Auto-generated method stub

        HinhChuNhat hinhChuNhat = new HinhChuNhat();
        HinhTron hinhTron = new HinhTron();
        TamGiac tamGiac = new TamGiac();
        nhapHinhVe(hinhChuNhat, hinhTron, tamGiac);

    }

    public static void nhapHinhVe(HinhChuNhat hinhChuNhat, HinhTron hinhTron, TamGiac tamGiac) {
        List<HinhChuNhat> hinhChuNhats = new ArrayList<>();
        List<HinhTron> hinhTrons = new ArrayList<>();
        List<TamGiac> tamGiacs = new ArrayList<>();
        System.out.println("1.Nhap hinh chu nhat");
        System.out.println("2.Nhap hinh tron");
        System.out.println("3.Nhap hinh tam giac");
        System.out.println("4. Xuat thong tin tat ca hinh chu nhat");
        System.out.println("5. Xuat thong tin tat ca hinh tron");
        System.out.println("6. Xuat thong tin tat ca hinh tam giac");
        System.out.println("7. Xuat thong tin dien tich hinh chu nhat lon nhat");
        System.out.println("8.Xuat thong tin dien tich hinh tron lon nhat");
        System.out.println("9.Xuat thong tin dien tich hinh tam giac lon nhat");
        System.out.println("10. Thoat");

        Scanner scan = new Scanner(System.in);
        int x = 10;

        do {
            System.out.println("Nhap chuc nang");
            x = scan.nextInt();
            switch (x) {

            case 1:
                System.out.println("Chuc nang nhap hinh chu nhat");
                hinhChuNhat.nhap();
                hinhChuNhats.add(hinhChuNhat);
                break;
            case 2:
                System.out.println("Chuc nang nhap hinh tron");
                hinhTron.nhap();
                hinhTrons.add(hinhTron);
                break;
            case 3:
                System.out.println("Chuc nang nhap hinh tam giac");
                tamGiac.nhap();
                tamGiacs.add(tamGiac);
                break;
            case 4:
                System.out.println("Chuc nang Xuat thong tin tat ca hinh chu nhat");
                for (int i = 0; i < hinhChuNhats.size(); i++) {
                    System.out.println("---------");
                    hinhChuNhats.get(i).xuat();

                }
                System.out.println("Tong cong co " + hinhChuNhats.size() + " hinh chu nhat");
                break;
            case 5:
                System.out.println("Chuc nang Xuat thong tin tat ca hinh tron ");
                for (HinhVe hinhTro : hinhTrons) {
                    System.out.println("---------");
                    hinhTro.xuat();

                }
                System.out.println("Tong cong co " + hinhTrons.size() + " hinh tron");
                break;
            case 6:
                System.out.println("Chuc nang Xuat thong tin tat ca hinh tam giac");
                for (HinhVe hinhTamGiac : tamGiacs) {
                    System.out.println("---------");
                    hinhTamGiac.xuat();
                }
                System.out.println("Tong cong co " + tamGiacs.size() + " hinh tam giac");
                break;

            case 7:
                System.out.println("Chuc nang Xuat thong tin dien tich hinh chu nhat lon nhat");
                int temp = 0;
                float max = hinhChuNhats.get(0).tinhDienTich(hinhChuNhats.get(0));
                for (int i = 1; i < hinhChuNhats.size() - 1; i++) {
                    System.out.println("---------");
                    if (max < hinhChuNhats.get(i).tinhDienTich(hinhChuNhats.get(i))) {
                        max = hinhChuNhats.get(i).tinhDienTich(hinhChuNhats.get(i));
                        temp = i;

                    }
                }
                System.out.println(" dien tich lon nhat la " + max);
                break;
            case 8:
                System.out.println("Chuc nang Xuat thong tin dien tich hinh tron lon nhat");

                float maxTron = hinhTrons.get(0).tinhDienTich(hinhTrons.get(0));
                for (int i = 1; i < hinhTrons.size() - 1; i++) {
                    System.out.println("---------");
                    if (maxTron < hinhTrons.get(i).tinhDienTich(hinhTrons.get(i))) {
                        maxTron = hinhTrons.get(i).tinhDienTich(hinhTrons.get(i));

                    }
                }
                System.out.println(" dien tich lon nhat la " + maxTron);
                break;
            case 9:
                System.out.println("Chuc nang Xuat thong tin dien tich hinh tam giac lon nhat");

                float maxTamGiac = tamGiacs.get(0).tinhDienTich(tamGiacs.get(0));
                for (int i = 1; i < tamGiacs.size() - 1; i++) {
                    System.out.println("---------");
                    if (maxTamGiac < tamGiacs.get(i).tinhDienTich(tamGiacs.get(i))) {
                        maxTamGiac = tamGiacs.get(i).tinhDienTich(tamGiacs.get(i));

                    }
                }
                System.out.println(" dien tich lon nhat la " + maxTamGiac);
                break;

            default:
                System.out.println("Tam biet");
                break;
            }
        } while (true);

    }

}
