/**
 * 
 */
package hcmute.duy;

import java.util.Scanner;

/**
 * @author duytl.xr
 *
 */
public abstract class HinhVe {
    private float toaDoTamX;
    private float toaDoTamY;
    private String mauSac;

    public float getToaDoTamX() {
        return toaDoTamX;
    }

    public void setToaDoTamX(float toaDoTamX) {
        this.toaDoTamX = toaDoTamX;
    }

    public float getToaDoTamY() {
        return toaDoTamY;
    }

    public void setToaDoTamY(float toaDoTamY) {
        this.toaDoTamY = toaDoTamY;
    }

    public String getMauSac() {
        return mauSac;
    }

    public void setMauSac(String mauSac) {
        this.mauSac = mauSac;
    }

    /**
     * 
     */
    public HinhVe() {
        super();
    }

    public void nhap() {
        Scanner scan = new Scanner(System.in);
        System.out.println("Nhap toa do x");
        setToaDoTamX(scan.nextFloat());
        System.out.println("Nhap toa do y");
        setToaDoTamY(scan.nextFloat());
        System.out.println("Nhap mau sac");
        setMauSac(scan.next());
    }

    public void xuat() {
        System.out.println(getToaDoTamX());
        System.out.println(getToaDoTamY());
        System.out.println(getMauSac());

    }



}
