/**
 * 
 */
package hcmute.duy;

import java.util.Scanner;

/**
 * @author duytl.xr
 *
 */
public class HinhTron extends HinhVe {

    private float banKinh;

    public float getBanKinh() {
        return banKinh;
    }

    public void setBanKinh(float banKinh) {
        this.banKinh = banKinh;
    }

    /**
     * 
     */
    public HinhTron() {
        super();
    }

    @Override
    public void nhap() {
        // TODO Auto-generated method stub
        super.nhap();
        System.out.println("Nhap ban kinh ");
        Scanner scan = new Scanner(System.in);
        setBanKinh(scan.nextFloat());
    }

    @Override
    public void xuat() {
        // TODO Auto-generated method stub
        super.xuat();
        System.out.println(getBanKinh());

    }

    public float tinhDienTich(HinhTron hinhTron) {
        return (hinhTron.getBanKinh() * hinhTron.getBanKinh() * (float) 3.14);
    }

}
