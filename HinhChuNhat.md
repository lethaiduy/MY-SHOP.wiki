/**
 * 
 */
package hcmute.duy;

import java.util.Scanner;

/**
 * @author duytl.xr
 *
 */
public class HinhChuNhat extends HinhVe {
    public float getChieuRong() {
        return chieuRong;
    }

    public void setChieuRong(float chieuRong) {
        this.chieuRong = chieuRong;
    }

    public float getChieuDai() {
        return chieuDai;
    }

    public void setChieuDai(float chieuDai) {
        this.chieuDai = chieuDai;
    }

    private float chieuRong;
    private float chieuDai;

    @Override
    public void nhap() {
        // TODO Auto-generated method stub
        super.nhap();
        System.out.println("Nhap chieu rong");
        Scanner scan = new Scanner(System.in);
        setChieuRong(scan.nextFloat());
        System.out.println("Nhap chieu dai");
        setChieuDai(scan.nextFloat());
    }

    @Override
    public void xuat() {
        // TODO Auto-generated method stub
        super.xuat();
        System.out.println(getChieuRong());
        System.out.println(getChieuDai());
    }

    public float tinhDienTich(HinhChuNhat hinhChuNhat) {
        return (hinhChuNhat.getChieuDai() * hinhChuNhat.getChieuRong());
    }

}
