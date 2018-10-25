/**
 * 
 */
package hcmute.duy;

import java.util.Scanner;

/**
 * @author duytl.xr
 *
 */
public class TamGiac extends HinhVe {
    private float canhMot;
    private float canhHai;
    private float canhBa;

    public float getCanhMot() {
        return canhMot;
    }

    public void setCanhMot(float canhMot) {
        this.canhMot = canhMot;
    }

    public float getCanhHai() {
        return canhHai;
    }

    public void setCanhHai(float canhHai) {
        this.canhHai = canhHai;
    }

    public float getCanhBa() {
        return canhBa;
    }

    public void setCanhBa(float canhBa) {
        this.canhBa = canhBa;
    }

    /**
     * 
     */
    public TamGiac() {
        super();
    }

    @Override
    public void nhap() {
        // TODO Auto-generated method stub
        super.nhap();
        Scanner scan = new Scanner(System.in);
        System.out.println("Nhap chieu dai canh 1 ");
        setCanhMot(scan.nextFloat());
        System.out.println("Nhap chieu dai canh 2 ");
        setCanhHai(scan.nextFloat());
        System.out.println("Nhap chieu dai canh 3 ");
        setCanhBa(scan.nextFloat());
    }

    @Override
    public void xuat() {
        // TODO Auto-generated method stub
        super.xuat();
        System.out.println(getCanhMot());
        System.out.println(getCanhHai());
        System.out.println(getCanhBa());

    }

    public float tinhDienTich(TamGiac tamGiac) {
        float p = (tamGiac.getCanhMot() + tamGiac.getCanhHai() + tamGiac.getCanhBa()) / 2;
        float res = (float) Math.sqrt(p * (p - tamGiac.getCanhMot()) * (p - tamGiac.getCanhHai()) * (p - tamGiac.getCanhBa()));
        return res;
    }

}
