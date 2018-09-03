```java
public static void replaceHttp(String filePath) throws Exception {
  LinkedList<File> list = new LinkedList<File>();
  File file = new File(filePath);
  if(file.exists()) {
    File[] files = file.listFiles();
    if(files != null && files.length > 0) {
      for (int i = 0; i < files.length; i++) {
         if (files[i].isDirectory()) {  //目录
           list.add(files[i]);
         } else {
           File leafFile = files[i];
           String leafFileName = leafFile.getName();
           String[] index = leafFileName.split("\\.");
           String suffix = index[index.length-1];						
           if("js".equals(suffix) || "css".equals(suffix) || "jsp".equals(suffix)|| "html".equals(suffix) ||"htm".equals(suffix) || "inc".equals(suffix)){
             readFileByLines(leafFile, leafFile.getPath());
           }
         }
      }
				
      File temp_file;
      while (!list.isEmpty()) {
        temp_file = list.removeFirst();
        files = temp_file.listFiles();
         for (File file2 : files) {
           if (file2.isDirectory()) {
             list.add(file2);
           } else {
             File leafFile = file2;
             String leafFileName = leafFile.getName();
             String[] index = leafFileName.split("\\.");
             String suffix = index[index.length-1];					
             if("js".equals(suffix) || "css".equals(suffix) || "jsp".equals(suffix)|| "html".equals(suffix) ||"htm".equals(suffix) || "inc".equals(suffix)){
                readFileByLines(leafFile, leafFile.getPath());
             }
           }
         }
       }
     }
   }
}		
```

```java
	/**
     * 以行为单位读取文件
	 * @throws Exception 
     */
    private static void readFileByLines(File file, String filePath) throws Exception {
        BufferedReader reader = null;
        try {
            reader = new BufferedReader(new FileReader(file));
            String tempString = null;
            int line = 1;
            // 一次读入一行，直到读入null为文件结束
            while ((tempString = reader.readLine()) != null) {
            	String regEx = "(.*?)http://(.*?)";
            	if(Pattern.matches(regEx, tempString)) {
            		replaceHttpUseLine(filePath);		
            	}
                line++;
            }
            reader.close();
        } catch (IOException e) {
            e.printStackTrace();
        } finally {
            if (reader != null) {
                try {
                    reader.close();
                } catch (IOException e1) {
                	
                }
            }
        }
    

```
```java
/**
   * 替换具体内容  
   * @param filePath
   * @throws Exception
   */
  private static void replaceHttpUseLine(String filePath) throws Exception{		
     
    File file = new File(filePath);
    Long fileLength = file.length();
    byte[] fileContext = new byte[fileLength.intValue()]; //字节流数组
    FileInputStream in = new FileInputStream(filePath);
    in.read(fileContext); //将内容读入到数组中
    in.close();
       
    String str = new String(fileContext, "UTF-8");
    str = str.replaceAll("http://","//");
 
    FileOutputStream out = new FileOutputStream(filePath);
    out.write(str.getBytes("UTF-8"));
    out.flush();
    out.close();
  }

```