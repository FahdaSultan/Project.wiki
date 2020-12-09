 int num1 , num2;
       public void check(String s, String ss){
           num1=Integer.parseInt(s);
           num2=Integer.parseInt(ss);
          //InputStream  m;
        Thread t= new Thread(){
            public void run(){
                int w=0;
            // m = new FileInputStream(new File("C:\\Users\\hp.000\\Downloads"));
                while(w==0){
                    Calendar c=new GregorianCalendar();
                    int h=c.get(Calendar.HOUR);
                    int m=c.get(Calendar.MINUTE);
                    if( num1==h && num2==m){
                        JOptionPane.showMessageDialog(null, "take your medicine please ");
                        break;
                    }
                }
            }
        };
      
        t.setPriority(Thread.MIN_PRIORITY);
        t.start();
       
    }