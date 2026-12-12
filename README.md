# Java-POS-SYSTEM

JAVAPOS_XAMPP - GUIDE ON HOW TO RUN IT

1. EXTRACT THE FOLDER:
   - Extract the entire 'JavaPOS_XAMPP' folder onto your computer (for example, to your Desktop or NetBeansProjects).

2. SET UP THE DATABASE IN XAMPP:
   - Open the XAMPP Control Panel and start MySQL and Apache.
   - Open http://localhost/phpmyadmin in your browser.
   - Go to the 'SQL' tab (or the 'Import' tab) and run the 'database/javapos.sql' file.

3. ADD THE MYSQL CONNECTOR/J DRIVER:
   - Download 'mysql-connector-j-*.jar' from the official MySQL website.
   - Put it inside the 'lib/' folder.

4. OPEN IT IN APACHE NETBEANS:
   - Option A (Direct Open): In NetBeans, go to File > Open Project and select 'JavaPOS_XAMPP'.
   - Option B (Manual Copy): In NetBeans, create a new Java with Ant > Java Application named 'JavaPOS_XAMPP', then copy and paste the entire contents of the 'src/' folder into it.
   - Right-click Libraries > Add JAR/Folder and select 'mysql-connector-j-*.jar' from 'lib/'.

5. RUN THE SYSTEM:
   - Press F6 in NetBeans to open LoginForm.
   - Admin login: admin / admin123
   - Cashier login: cashier / cashier123
