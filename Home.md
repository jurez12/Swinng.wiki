import java.io.BufferedReader;
import java.io.BufferedWriter;
import java.io.ByteArrayInputStream;
import java.io.File;
import java.io.FileInputStream;
import java.io.FileNotFoundException;
import java.io.FileOutputStream;
import java.io.FileReader;
import java.io.FileWriter;
import java.io.IOException;
import java.io.InputStream;
import java.io.InputStreamReader;
import java.io.OutputStream;
import java.nio.charset.Charset;
import java.sql.DriverManager;
import java.sql.ResultSet;
import java.sql.SQLException;
import java.util.ArrayList;
import java.util.Date;
import java.util.List;
import java.util.Properties;
import java.io.File;
import java.io.IOException;
import javax.swing.JFrame; 
import javax.swing.JPanel;
import javax.swing.JComboBox; 
import javax.swing.JButton; 
import javax.swing.JLabel; 
import javax.swing.JList; 
import java.awt.event.ActionEvent;
import java.awt.event.ActionListener;
import java.awt.event.ItemEvent;
import java.awt.event.ItemListener;
import java.awt.event.KeyEvent;
import javax.swing.BoxLayout;
import javax.swing.AbstractButton;
import javax.swing.ButtonGroup;
import javax.swing.Icon;
import javax.swing.ImageIcon;
import javax.swing.JFrame;
import javax.swing.JMenu;
import javax.swing.JMenuBar;
import javax.swing.JRadioButtonMenuItem;
import java.applet.Applet;
import java.awt.BorderLayout;
import java.awt.event.ActionListener; 
import java.awt.event.ActionEvent;
import javax.swing.JButton;
import javax.swing.JFrame;
import javax.swing.JPanel;
import javax.xml.parsers.DocumentBuilder;
import javax.xml.parsers.DocumentBuilderFactory;
import javax.xml.parsers.ParserConfigurationException;
import javax.xml.transform.OutputKeys;
import javax.xml.transform.Transformer;
import javax.xml.transform.TransformerConfigurationException;
import javax.xml.transform.TransformerException;
import javax.xml.transform.TransformerFactory;
import javax.xml.transform.dom.DOMSource;
import javax.xml.transform.stream.StreamResult;
import org.w3c.dom.Document;
import org.w3c.dom.Element;
import org.w3c.dom.Node;
import org.w3c.dom.NodeList;
import org.xml.sax.SAXException;
import oracle.oats.scripting.modules.basic.api.*;
import oracle.oats.scripting.modules.basic.api.exceptions.AbstractScriptException;
import oracle.oats.scripting.modules.http.api.*;
import oracle.oats.scripting.modules.http.api.HTTPService.*;
import oracle.oats.scripting.modules.utilities.api.*;
import oracle.oats.scripting.modules.utilities.api.sql.*;
import oracle.oats.scripting.modules.utilities.api.xml.*;
import oracle.oats.scripting.modules.utilities.api.file.*;
import oracle.oats.scripting.modules.webService.api.*;
import oracle.oats.scripting.modules.webService.api.WSService.*;
import javax.swing.*;
import java.awt.*;
import java.awt.event.ActionEvent;
import java.awt.event.ActionListener;
import java.awt.event.ItemEvent;
import java.awt.event.ItemListener;
import java.awt.event.WindowAdapter;
import java.awt.event.WindowEvent;
import java.awt.event.WindowListener;
import java.util.concurrent.atomic.AtomicReference;
/**
* The NewOrderCreationswsdl program implements Order Creations
* 
* @author  Suresh Babu G, Dell Print Team, End-End Testing.
* @version 1.0
* @since   28-05-2015
*/
@SuppressWarnings("unused")
public class script extends IteratingVUserScript{
	@ScriptService oracle.oats.scripting.modules.utilities.api.UtilitiesService utilities;
	@ScriptService oracle.oats.scripting.modules.http.api.HTTPService http;
	@ScriptService oracle.oats.scripting.modules.webService.api.WSService ws;

	String workingDir = System.getProperty("user.dir");
	boolean ORDER_NUMBER_UPDATED = false;
//	String skuItem;
//	int numberOfOrdersCount;

//	int selectedEnvironmentIndex;
	static Logger log = new Logger();
	static Database db = new Database();

	public void initialize() throws Exception {
	}
	
	 public static String sequences(String input1) {
	        String[] finalValue = input1.split(",");
	        while (finalValue.length >1) {
                String newValue = "";
		        for(int count = 0; count < finalValue.length-1; count++) {
		        	newValue += Integer.valueOf(finalValue[count+1])- Integer.valueOf(finalValue[count]) + ",";
		        }
		        finalValue = newValue.split(",");
	        } 
	        return finalValue[0];
	 }
	 
	private static void removeEmpty() throws IOException {
		 BufferedReader in = new BufferedReader( new FileReader( GLOBAL.orderCreationDestXmlFile ) );
	        String line;
	        StringBuilder buf = new StringBuilder();
	        while( (line = in.readLine()) != null ) {
	            buf.append( line );
	        }
	        in.close();
	        StringBuilder newbuf = new StringBuilder();
	        newbuf.append(buf.toString().replaceAll("[\\\r\\\n]+",""));
	        // write file
	        BufferedWriter out = new BufferedWriter( new FileWriter(GLOBAL.parentDir + "NOEMPTY.xml" ) );
	        out.write( newbuf.toString());
	        out.close();
	}
	
	private static void copyFileUsingStream(File orderCreationXmlFile2, File orderCreationDestXmlFile2) throws IOException {
	    InputStream is = null;
	    OutputStream os = null;
	    try {
	        is = new FileInputStream(orderCreationXmlFile2);
	        os = new FileOutputStream(orderCreationDestXmlFile2);
	        byte[] buffer = new byte[1024];
	        int length;
	        while ((length = is.read(buffer)) > 0) {
	            os.write(buffer, 0, length);
	        }
	    } finally {
	        is.close();
	        os.close();
	    }
	}
	
	private String getXmlContent() throws IOException {
		StringBuilder sb = new StringBuilder();
	    BufferedReader br = new BufferedReader(new FileReader(GLOBAL.orderCreationDestXmlFile));
	    String sCurrentLine = "";
	    System.out.println("wsdl reading is " + GLOBAL.orderCreationDestXmlFile);
	    while (( sCurrentLine = br.readLine()) != null) {
	       sb.append(sCurrentLine);
	    }
        return sb.toString();
	}
	
	public void getNextValue() throws IOException {
		if (ORDER_NUMBER_UPDATED == false) {
	   		int orderNumberInt = Integer.valueOf(GLOBAL.ORDER_NUMBER);
	   		orderNumberInt++;
	   		updateOrderNumber(orderNumberInt +"");
	   		GLOBAL.ORDER_NUMBER = orderNumberInt + "";
	   		ORDER_NUMBER_UPDATED = true;
		}
	}

//	public boolean OrderStatus() throws ClassNotFoundException, IOException {
//		db.getOrderStatus(GLOBAL.ORDER_NUMBER);
//		return false;
//	}
//	
	public String createOrders() throws Exception {
		String orderNumber = createOrderGuI();
		String envAndOrderNumber = "", env ="";
		System.out.println("The Environment : " + envAndOrderNumber);
		if (GLOBAL.RUN_ENVIRONMENT.contains("sit")) {
			 env = "GE2";
 		} else {
 			 env = "DIT2";
 		}
		envAndOrderNumber = env + ";" + orderNumber ;
		return envAndOrderNumber;
	}

	private void increamentOrderNumber() throws IOException {
		   int orderNumber = Integer.valueOf(getOrderNumber());
		   System.out.println("Order Before Incremented " + orderNumber);
	   		updateOrderNumber(++orderNumber +"");
	   		System.out.println("Order Number Incremented " + orderNumber);
	}
	
	private String getOrderNumber() throws IOException {
		FileInputStream in= new FileInputStream (GLOBAL.Prop_File);
		Properties prop = new Properties();
		prop.load(in);
		String orderNumber = (String) prop.get("orderno");
		System.out.println("The order no" + orderNumber );
		GLOBAL.ORDER_NUMBER = orderNumber;
		return orderNumber;
	}

	private void updateOrderNumber(String orderno) throws IOException {
		Properties prop = new Properties();
		FileOutputStream out = new FileOutputStream(GLOBAL.Prop_File);
		prop.setProperty("orderno", orderno);
		prop.store(out, null);
		out.close();
	}
	
	private String createOrderGuI() throws IOException, SQLException,
		ClassNotFoundException, ParserConfigurationException, SAXException,
		TransformerException, Exception, AbstractScriptException,
		InterruptedException {
		boolean execute = true;
		BufferedReader buffer=new BufferedReader(new InputStreamReader(System.in));
		setErrorRecovery(HttpErrorRecovery.ERR_ZERO_LENGTH_DOWNLOAD,ErrorRecoveryAction.Ignore); 
		GLOBAL.ORDER_NUMBER = getOrderNumber();
		GLOBAL.orderCreationDestXmlFile = GLOBAL.parentDir+ "xml/"  + GLOBAL.ORDER_NUMBER +".xml";
		System.out.println ("The path is " + GLOBAL.orderCreationXmlFile);
        GUI gui = new GUI();
        increamentOrderNumber();
        gui.execute();
        System.out.println("The output GLOBAL.ExecuteWSDL : " +GLOBAL.ExecuteWSDL );
    	GLOBAL.numberOfOrdersCount = 0;
    	while(GLOBAL.ExecuteWSDL == false) {
        	System.out.println("Waiting to set exeucte");
        	Thread.sleep(5000);
				while(GLOBAL.ExecuteWSDL == true) {
					break;
				}
		}
    	 gui = executeWsdl(gui);
		System.out.println("Completed");
		return GLOBAL.ORDER_NUMBER;
	}

	private GUI executeWsdl(GUI gui) throws IOException,
			ParserConfigurationException, SAXException, TransformerException,
			Exception, AbstractScriptException, ClassNotFoundException,
			SQLException, InterruptedException {
		System.out.println("The output true ?  GLOBAL.ExecuteWSDL : " +GLOBAL.ExecuteWSDL );
		copyFileUsingStream(new File(GLOBAL.orderCreationXmlFile), new File(GLOBAL.orderCreationDestXmlFile));
		long startTime = 0;
		System.out.println("Started to set exeucte" + GLOBAL.numberOfOrdersCount);
		String ordereCreationDetails = "";
		for (int count = 0; count < GLOBAL.numberOfOrdersCount; count++) {
			createOrderNumber(); 
			//updateOrderNumber();
			removeEmpty();
			String skudescription = "No SKU Items are : " + GLOBAL.skuItemList.size() + "\n";
			for (String skuItem: GLOBAL.skuItemList ) {
				skudescription =  skudescription + " Sku Item : " + skuItem + "\t";
			}
			
			ordereCreationDetails = "INSERTING INTO INT1/INT2 JOB WITH FOLLOWING DETAILS: " + "\n Org Id :" + GLOBAL.ORG_ID + 
		   		"\n Order Number : " + GLOBAL.ORDER_NUMBER
				+"\n Order Type : " + GLOBAL.order_Type_Id  +
				"\n ORDERED_QUANTITY : " + GLOBAL.ORDERED_QUANTITY + 
				"\n Payment Term Id : " + GLOBAL.PAYMENT_TERM_ID  + 
				"\n" + skudescription + 
				"\n Fraud Hold : " + GLOBAL.FRAUD_HOLD +
				"\n IS_COMPLIANT : " + GLOBAL.IS_COMPLIANT + 
				"\n Environment : " +  GLOBAL.RUN_ENVIRONMENT;

			log.info(ordereCreationDetails);
			//popup(ordereCreationDetails);
			String reqXMl = getXmlContent();
			System.out.println ("oRIGINAL "+ GLOBAL.orderCreationXmlFile + " dESTINATION " +  GLOBAL.orderCreationDestXmlFile);
			startTime = System.currentTimeMillis();
			ws.post(5, GLOBAL.RUN_ENVIRONMENT,
			reqXMl ,
				http.headers(
						http.header("Content-Type",
								"text/xml;charset=UTF-8",
								Header.HeaderAction.Modify),
						http.header(
								"SOAPAction",
								"\"http://xmlns.dell.com/ABCSImpl/DOMS_Customer/Core/CustomerParty/SyncCustomerPartyList\"",
								Header.HeaderAction.Modify)), true, null,
				null);
		}
		
		String resultDb = db.verifyOrderInOmegaDb(GLOBAL.ORDER_NUMBER);
		long endTime   = System.currentTimeMillis();
		long totalTime = endTime - startTime;
		float seconds =  totalTime/1000;
		float minutes =  ((totalTime/1000)/60);
		String timeInfo = " Total Order Creation Time \n Milliseconds : " + totalTime + "\n Total Seconds : " +seconds  + "\n Total Minutes :" + minutes;
		log.info(timeInfo);
		if(gui.excuteOrNot
				 (resultDb + "\n " + ordereCreationDetails + timeInfo +  "\n Do you like to Process Order until AR") == true) {
			 gui = null;
		} else {
			 gui = null;
			 gui = new GUI();
			 gui.execute();
		}
		return gui;
	}
	

	
	public void updateOrderNumber() throws ParserConfigurationException, SAXException, IOException, TransformerException {
		DocumentBuilderFactory docFactory = DocumentBuilderFactory.newInstance();
		DocumentBuilder docBuilder = docFactory.newDocumentBuilder();
		Document doc = docBuilder.parse(GLOBAL.orderCreationXmlFile);
		Node orderElements = doc.getElementsByTagName("P_HEADER_REC").item(0);
		NodeList list = orderElements.getChildNodes();
	 
		for (int i = 0; i < list.getLength(); i++) {
               Node node = list.item(i);
			    if ("ORDER_NUMBER".equals(node.getNodeName())) {
					getNextValue();
					log("Inserting ORDER_NUMBER " + GLOBAL.ORDER_NUMBER);
					node.setTextContent(GLOBAL.ORDER_NUMBER);
			    }
	
	            if ("ORIG_SYS_DOCUMENT_REF".equals(node.getNodeName())) {
	            	getNextValue();
	            	log("Inserting ORIG_SYS_DOCUMENT_REF " + GLOBAL.ORDER_NUMBER);
	            	node.setTextContent(GLOBAL.ORDER_NUMBER);
			   }
		}

		Node lineItemsNode =   doc.getElementsByTagName("P_LINE_TBL").item(0);
		NodeList lineItemlist = lineItemsNode.getChildNodes();
		int length_Of_Item  = doc.getElementsByTagName("P_LINE_TBL_ITEM").getLength();
		log("Updated Order file length of  children new " +  doc.getElementsByTagName("P_LINE_TBL_ITEM").getLength());
			for(int childrens = 0 ; childrens < length_Of_Item; childrens++) {
				orderElements = doc.getElementsByTagName("P_LINE_TBL_ITEM").item(childrens);
				list = orderElements.getChildNodes();
				for (int i = 0; i < list.getLength(); i++) {
                   Node node = list.item(i);
				   if ("ORDER_NUMBER".equals(node.getNodeName())) {
					   getNextValue();
					   log("Inserting ORDER_NUMBER " + GLOBAL.ORDER_NUMBER);
					   node.setTextContent(GLOBAL.ORDER_NUMBER);
				   }
		            if ("ORIG_SYS_DOCUMENT_REF".equals(node.getNodeName())) {
		            	getNextValue();
		            	log("Inserting ORIG_SYS_DOCUMENT_REF " + GLOBAL.ORDER_NUMBER);
		            	node.setTextContent(GLOBAL.ORDER_NUMBER);
				   }
				}
			}		
			
		TransformerFactory transformerFactory = TransformerFactory.newInstance();
		Transformer transformer = transformerFactory.newTransformer();
		DOMSource source = new DOMSource(doc);
		StreamResult result = new StreamResult(new File(GLOBAL.orderCreationXmlFile));
		log("the string is " + source.toString());
		transformer.transform(source, result);
	}
	public void log(String log) {
		//System.out.println(log);
	}
	
	public void createOrderNumber() {
		 ORDER_NUMBER_UPDATED = false;
		 try {
			DocumentBuilderFactory docFactory = DocumentBuilderFactory.newInstance();
			docFactory.setIgnoringElementContentWhitespace(true); 
			DocumentBuilder docBuilder = docFactory.newDocumentBuilder();
			Document doc = docBuilder.parse(GLOBAL.orderCreationDestXmlFile);
			Node orderElements = doc.getElementsByTagName("P_HEADER_REC").item(0);
			NodeList list = orderElements.getChildNodes();
		 
			for (int i = 0; i < list.getLength(); i++) {
                   Node node = list.item(i);
				    if ("ORDER_NUMBER".equals(node.getNodeName())) {
						getNextValue();
						log("Inserting ORDER_NUMBER " + GLOBAL.ORDER_NUMBER);
						node.setTextContent(GLOBAL.ORDER_NUMBER);
				    }
				    
				    if ("ORDER_TYPE_ID".equals(node.getNodeName())) {
				    	log("Inserting ORDER Type " + GLOBAL.order_Type_Id);
						node.setTextContent(GLOBAL.order_Type_Id);
				    }
		 
		            if ("ORIG_SYS_DOCUMENT_REF".equals(node.getNodeName())) {
		            	getNextValue();
		            	log("Inserting ORIG_SYS_DOCUMENT_REF " + GLOBAL.ORDER_NUMBER);
		            	node.setTextContent(GLOBAL.ORDER_NUMBER);
				   }
		           if ("PAYMENT_TERM_ID".equals(node.getNodeName())) {
		        	   log("Inserting PAYMENT_TERM_ID " + GLOBAL.PAYMENT_TERM_ID);
		            	node.setTextContent(GLOBAL.PAYMENT_TERM_ID);
				   }
		           
		           if ("IS_FRAUD".equals(node.getNodeName())) {
		        	   log("Inserting Fraud HOld "  + GLOBAL.FRAUD_HOLD);
		            	node.setTextContent(GLOBAL.FRAUD_HOLD);
				   }
		           if ("IS_COMPLIANT".equals(node.getNodeName())) {
		        	   log("Inserting Fraud HOld "  + GLOBAL.IS_COMPLIANT);
		            	node.setTextContent(GLOBAL.IS_COMPLIANT);
				   }
			}
			int lineItemCount = 0;
			for (;;) {
				Node lineItemsNode =   doc.getElementsByTagName("P_LINE_TBL").item(0);
				NodeList lineItemlist = lineItemsNode.getChildNodes();
				int length_Of_Item  = doc.getElementsByTagName("P_LINE_TBL_ITEM").getLength();
				log("length of children " +  length_Of_Item);
				for(int count = GLOBAL.skuItemList.size(); count < length_Of_Item; count++) {
					try {
					 Node node = doc.getElementsByTagName("P_LINE_TBL_ITEM").item(count);
					    if ("P_LINE_TBL_ITEM".equals(node.getNodeName())) {
					    	 node.getParentNode().removeChild(node);
					    	 log("Index which is used to remove from 12 lineitem are " + count + "Sku length " +  GLOBAL.skuItemList.size());
					    	 log("Removing index of sku " + count );
					    }
					    doc.normalize();
	
					} catch(Exception e) {
						log("Error Index which is used to remove from 12 lineitem are " + count + "Sku length " +  GLOBAL.skuItemList.size() +"Error " + e);
					}
				} 
				
				lineItemCount = doc.getElementsByTagName("P_LINE_TBL_ITEM").getLength();
				log("lineItem count " + lineItemCount + "Sku size " +  GLOBAL.skuItemList.size());
				 if (lineItemCount ==  GLOBAL.skuItemList.size()) {
					 break;
				 }
				 
			} 
			//System.out.println("length of  children new " +  doc.getElementsByTagName("P_LINE_TBL_ITEM").getLength());
			for(int childrens = 0; childrens < GLOBAL.skuItemList.size(); childrens++) {
				try {
					log("Childresn " + childrens);
				Node lineItemElementsAttribute = doc.getElementsByTagName("P_LINE_TBL_ITEM").item(childrens);
				 list = lineItemElementsAttribute.getChildNodes();
				 log("The length of line item index " + childrens  + " Lenght of elememnts line item attributes "  + list.getLength());
					for (int i = 0; i < list.getLength(); i++) {
	                   Node node = list.item(i);
					   if ("ORDER_NUMBER".equals(node.getNodeName())) {
						   getNextValue();
						   log("Inserting ORDER_NUMBER " + GLOBAL.ORDER_NUMBER);
						   node.setTextContent(GLOBAL.ORDER_NUMBER);
					   }
					   if ("ORDERED_ITEM".equals(node.getNodeName())) {
						   log("Inserting ORDERED_ITEM " + GLOBAL.ORDER_NUMBER);
						   node.setTextContent(GLOBAL.skuItemList.get(childrens));
					   }
			 
			            if ("ORIG_SYS_DOCUMENT_REF".equals(node.getNodeName())) {
			            	getNextValue();
			            	log("Inserting ORIG_SYS_DOCUMENT_REF " + GLOBAL.ORDER_NUMBER);
			            	node.setTextContent(GLOBAL.ORDER_NUMBER);
					   }
			            
			            if ("PAYMENT_TERM_ID".equals(node.getNodeName())) {
			            	log("Inserting PAYMENT_TERM_ID " + GLOBAL.PAYMENT_TERM_ID);
			            	node.setTextContent(GLOBAL.PAYMENT_TERM_ID);
					   }
			            
			            if ("ORDERED_QUANTITY".equals(node.getNodeName())) {
			            	log("Inserting ORDERED_QUANTITY " + GLOBAL.ORDERED_QUANTITY);
			            	System.out.println("The Quantity " +GLOBAL.ORDERED_QUANTITY );
			            	node.setTextContent(GLOBAL.ORDERED_QUANTITY);
					   }
			            
			            
					}
				} catch(Exception e) {
					System.out.println("Error " + e);
				}
			}		
			orderElements = doc.getElementsByTagName("P_TERMS_TBL_ITEM").item(0);
			list = orderElements.getChildNodes();
			for (int i = 0; i < list.getLength(); i++) {
                 Node node = list.item(i);
		         if ("PAYMENT_TERM_ID".equals(node.getNodeName())) {
		        	 log("Inserting PAYMENT_TERM_ID " + GLOBAL.PAYMENT_TERM_ID);
		            	node.setTextContent(GLOBAL.PAYMENT_TERM_ID);
				  }
			}
			
			TransformerFactory transformerFactory = TransformerFactory.newInstance();
			Transformer transformer = transformerFactory.newTransformer();
			
			DOMSource source = new DOMSource(doc);
			
			GLOBAL.orderCreationDestXmlFile =  GLOBAL.parentDir + "xml/"  + GLOBAL.ORDER_NUMBER +".xml";
			StreamResult result = new StreamResult(new File(GLOBAL.orderCreationDestXmlFile));
			log("the string is " + source.toString());
			transformer.transform(source, result);
			log("Updated Order Creation Xml Done");
	   } catch (ParserConfigurationException pce) {
			pce.printStackTrace();
	   } catch (TransformerException tfe) {
			tfe.printStackTrace();
	   } catch (IOException ioe) {
			ioe.printStackTrace();
	   } catch (SAXException sae) {
			sae.printStackTrace();
	   }
	}
	
	@Override
	public void finish() throws Exception {
		// TODO Auto-generated method stub
	}

	@Override
	public void run() throws Exception {
		//createOrderGuI();
		Database db = new Database();
		//db.verifyOrderInOmegaDb("970256428");
		//db.verifyOCI200Status("970256428");
		//db.verifyOCIBkdAndHld("970256428");
	//	db.verifyOmegaCache("970256428");
		db.verifyOmega200("970256336");
	}
}

class GUI {
	static List<String> orgIdList = new ArrayList<String>();
	static List<String> orderTypeDescList = new ArrayList<String>();
	static List<String> paymentTermIdList = new ArrayList<String>();
	static List<String> environmentList = new ArrayList<String>();
	static List<String> skuAndDescriptionList = new ArrayList<String>();
	
	 public static void popup(String str) {
		 JOptionPane.showMessageDialog(frame, str);
	 }
	 
	 public static void close() {
		 ((JFrame) frame).dispose();
		 //frame = null;
	 }
	 
	 static JFrame frame = null;
	    static JButton createOrder = new JButton("Create Orders");
	 
		static Database db = new Database();
		static Logger log = new Logger();
		
	 public static void intialize() {
			skuAndDescriptionList.add("A0040318;US 3pp" + " Order Type");
			skuAndDescriptionList.add("A0039756;US 3pp" + " Order Type");
			skuAndDescriptionList.add("A0008570;US_Non_Product_Services" + " Order Type");
			skuAndDescriptionList.add("465-7758;US_Non_Product_Services" + " Order Type");
			skuAndDescriptionList.add("A4748745;US_Missing_Wrong_Damaged" + " Order Type");
			skuAndDescriptionList.add("CID10529;US_ORDER" + " Order Type");
			skuAndDescriptionList.add("332-0446;US_ORDER" + " Order Type");
			skuAndDescriptionList.add("465-7758;US_ORDER" + " Order Type");
			

			orderTypeDescList.add("US 3rd Party order");
			orderTypeDescList.add("US Missing Wrong Damaged");
			orderTypeDescList.add("US Non Product Services");
			orderTypeDescList.add("US Order");
			
			environmentList.add("GE2");
			environmentList.add("DIT2");
			
			orgIdList.add("US");
			orgIdList.add("JP");
			orgIdList.add("RU");
			orgIdList.add("GB");
			
			paymentTermIdList.add("22150;PayPal");
			paymentTermIdList.add("1023;Prepaid");
			paymentTermIdList.add("1020;Global Credit/Debit Card");
			paymentTermIdList.add("40909;ZDFS DPAm");
	 }
	 
	  public static void execute() {
			frame = new JFrame("Order Creations");
			intialize();
		    frame.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
		    JPanel contentPane = new JPanel(new GridLayout(0,1));
		    GridBagConstraints constraints = new GridBagConstraints();
		    constraints.anchor = GridBagConstraints.CENTER;
		    constraints.insets = new Insets(10, 10, 10, 10);

		    int y = 0;
		    constraints.gridx = 0 ;
		    constraints.gridy = y;  
		    
		
	//No Of Orders
		    final JLabel howManyOrderLabel = new JLabel("Enter How Many Order Required");
		    setStyle(howManyOrderLabel);
		    final JTextField numberOfOrderText = new JTextField("", 10);
		    setStyle(numberOfOrderText);
		    contentPane.add(howManyOrderLabel, constraints);
		    constraints.gridx = 1;
		    constraints.gridy = y;  
		    contentPane.add(numberOfOrderText, constraints);
	//Environment	    
		    Label environmentLabel = new Label("Enter Your Environment");
		    ButtonGroup environmentGroup = new ButtonGroup();
		    setStyle(environmentLabel);
		    y++;
		    constraints.gridx = 0;
		    constraints.gridy = y;
	     contentPane.add(environmentLabel, constraints);
	     for (int index = 0; index < environmentList.size(); index++) {
	     	String radioButtonName = index+1 +  ":" + environmentList.get(index);
	  	    y++;
	  	    constraints.gridx = 1;
	     	constraints.gridy = y;
	         JRadioButton envRadioBtn = new JRadioButton(radioButtonName );
	         envRadioBtn.addActionListener(new ActionListener() {
	             public void actionPerformed(ActionEvent e) {
	                 JRadioButton btn = (JRadioButton) e.getSource();
	                 //System.out.println("The Order numbers " + numberOfOrderText.getText());
	                 //System.out.println("Selected Environment = " + btn.getName());
	                 int  selectedEnvironment = Integer.valueOf(btn.getName().split(":")[0]);
	                 selectedEnvironment--;
	                 if (environmentList.get(selectedEnvironment).equals("GE2")) {
	                	 GLOBAL.RUN_ENVIRONMENT = GLOBAL.GE2_WSDL;
	                	 
	         		} else if (environmentList.get(selectedEnvironment).equals("DIT2")) {
	         			GLOBAL.RUN_ENVIRONMENT = GLOBAL.DIT2_WSDL;
	         		}
	             }
	         	}
	         );
	         envRadioBtn.setName(radioButtonName);
	         environmentGroup.add(envRadioBtn);
	         contentPane.add(envRadioBtn, constraints);
	     }
	     y++;
	// Org ID
		 Label orgLabel = new Label("Choice ORG From Following Below:");
	     final JLabel orgInputLabel = new JLabel("Enter your own Org");
	     final JTextField orgInputTextbox = new JTextField("", 1);

	     setStyle(orgLabel);
	     constraints.gridx = 0;
	 	constraints.gridy = y;
	 	
	 	contentPane.add(orgLabel, constraints);        
	     ButtonGroup orgGroup = new ButtonGroup();
	     
	     for (int index = 0; index < orgIdList.size(); index++) {
	     	final int org_index = index;
	     	String orgLabelStr = index+1 +  ":" + orgIdList.get(index);
	     	y++;
	     	 constraints.gridx = 1;
	      	constraints.gridy = y;
	      	
	         JRadioButton orgRadioBtn = new JRadioButton(orgLabelStr );
	         orgRadioBtn.addActionListener(new ActionListener() {
	             public void actionPerformed(ActionEvent e) {
	                 try {
							GLOBAL.ORG_ID = db.getOrgId(orgIdList.get(org_index));
							// System.out.println("Selected ORG Id  = " + GLOBAL.ORG_ID);
						} catch (ClassNotFoundException e1) {
							// TODO Auto-generated catch block
							e1.printStackTrace();
						} catch (IOException e1) {
							// TODO Auto-generated catch block
							e1.printStackTrace();
						}
	             }
	         	}
	         );
	         orgRadioBtn.setName(orgLabelStr);
	         orgGroup.add(orgRadioBtn);
	         contentPane.add(orgRadioBtn, constraints);
	     }
	     y++;
	     constraints.gridx = 1;
	  	constraints.gridy = y;
	     contentPane.add(orgInputLabel, constraints);
	     constraints.gridx = 2;
	  	constraints.gridy = y;
	     contentPane.add(orgInputTextbox, constraints);
	//Org Type        
	     Label orgTypeLabel = new Label("Choice Order Type From Following Below:");
	     final JLabel orgTypeInputLabel = new JLabel("Enter your own Org Type");
	     final JTextField orgTypeInputTextbox = new JTextField("", 10);

	     y++;
	     setStyle(orgTypeLabel);
	     constraints.gridx = 0;
	  	constraints.gridy = y;
	     contentPane.add(orgTypeLabel, constraints);        
	     ButtonGroup orgTypeGroup = new ButtonGroup();
	     
	     for (int index = 0; index < orderTypeDescList.size(); index++) {
	     	final int org_Type_index = index;
	     	String orgLabelStr = index+1 +  ":" + orderTypeDescList.get(index);
	     	constraints.gridx = 1;
	      	constraints.gridy = y;
	      	y++;
	         JRadioButton orgTypeRadioBtn = new JRadioButton(orgLabelStr );
	         orgTypeRadioBtn.addActionListener(new ActionListener() {
	             public void actionPerformed(ActionEvent e) {
	                 try {
							
	                 	GLOBAL.order_Type_Id = db.getOrderTypeId(orderTypeDescList.get(org_Type_index));
							// System.out.println("Selected ORG Id  = " + GLOBAL.ORG_ID);
						} catch (ClassNotFoundException e1) {
							// TODO Auto-generated catch block
							e1.printStackTrace();
						} catch (IOException e1) {
							// TODO Auto-generated catch block
							e1.printStackTrace();
						} catch (SQLException e3) {
							// TODO Auto-generated ca5ch block
							e3.printStackTrace();
						} 
	             }
	         	}
	         );
	         orgTypeRadioBtn.setName(orgLabelStr);
	         orgTypeGroup.add(orgTypeRadioBtn);
	         contentPane.add(orgTypeRadioBtn, constraints);
	     }
	     constraints.gridx = 1;
	  	 constraints.gridy = y;
	  	
	     contentPane.add(orgTypeInputLabel, constraints);
	     constraints.gridx = 2;
	  	 constraints.gridy = y;
	     contentPane.add(orgTypeInputTextbox, constraints);
	     
	     y++;
	//SKU Item
	     Label skuLabel = new Label("Choice SKU From Following Below:");
	     final JLabel skuInputLabel = new JLabel("Add your own SKU Item");
	     final JTextField skuInputTextbox = new JTextField("", 10);
	     y++;
	     setStyle(skuLabel);
	     constraints.gridx = 0;
	  	constraints.gridy = y;
	     contentPane.add(skuLabel, constraints);        
	    // ButtonGroup skuITemsGroup = new ButtonGroup();
	     
	     for (int index = 0; index < skuAndDescriptionList.size(); index++) {
	     	final int sku_index = index;
	     	String skuAndDesStr[] = skuAndDescriptionList.get(index).split(";");
	     	String skuLabelStr = index+1 +  ": Sku Item " + skuAndDesStr[0] + " Description : " + skuAndDesStr[1];
	     	constraints.gridx = 1;
	      	constraints.gridy = y;
	      	y++;
	         JCheckBox skuItemCheckBox = new JCheckBox(skuLabelStr );
	         skuItemCheckBox.addActionListener(new ActionListener() {
	             public void actionPerformed(ActionEvent e) {
	                 	 String skuAndDesArry []= skuAndDescriptionList.get(sku_index).split(";");
	 					 GLOBAL.skuItemList.add(skuAndDesArry[0]);
							 //System.out.println("Selected Sku Id  = " + skuAndDesArry[0]);
		
	             }
	         	}
	         );
	         skuItemCheckBox.setName(skuLabelStr);
	     //    skuITemsGroup.add(skuItemCheckBox);
	         contentPane.add(skuItemCheckBox, constraints);
	     }
	     constraints.gridx = 1;
	  	constraints.gridy = y;
	  	
	     contentPane.add(skuInputLabel, constraints);
	     constraints.gridx = 2;
	  	constraints.gridy = y;
	     contentPane.add(skuInputTextbox, constraints);
	     
	     y++;
	     
	//Payment Type
	     Label paymentLabel = new Label("Choice Payment Term From Following Below:");
	     final JLabel paymentInputLabel = new JLabel("Your won Payment Type ID");
	     final JTextField paymentInputTextbox = new JTextField("", 10);
	     y++;
	     setStyle(paymentLabel);
	     constraints.gridx = 0;
	  	constraints.gridy = y;
	     contentPane.add(paymentLabel, constraints);        
	     ButtonGroup paymentIDGroup = new ButtonGroup();
	     
	     for (int index = 0; index < paymentTermIdList.size(); index++) {
	     	final int payment_index = index;
	     	String paymentTypeAndDescriptionArr[] = paymentTermIdList.get(index).split(";");
	     	String paymentDescLabelStr = index+1 +  ": Payment ID : " + paymentTypeAndDescriptionArr[0] + " Description : " + paymentTypeAndDescriptionArr[1];
	     	constraints.gridx = 1;
	      	constraints.gridy = y;
	      	y++;
	      	JRadioButton paymentRadioBox = new JRadioButton(paymentDescLabelStr );
	         paymentRadioBox.addActionListener(new ActionListener() {
	             public void actionPerformed(ActionEvent e) {
	                 	 GLOBAL.PAYMENT_TERM_ID = paymentTermIdList.get(Integer.valueOf(payment_index)).split(";")[0];
							// System.out.println(" Payment Term ID   = " + GLOBAL.PAYMENT_TERM_ID);
	             }
	         	}
	         );
	         paymentRadioBox.setName(paymentDescLabelStr);
	         paymentIDGroup.add(paymentRadioBox);
	         contentPane.add(paymentRadioBox, constraints);
	     }
	     constraints.gridx = 1;
	  	constraints.gridy = y;
	  	
	     contentPane.add(paymentInputLabel, constraints);
	     constraints.gridx = 2;
	  	constraints.gridy = y;
	     contentPane.add(paymentInputTextbox, constraints);
	     
	     y++;
	     
	     
	     //ORDERED_QUANTITY
	     Label orderQuantityLabel = new Label("Enter Order Quantity");
	     final JTextField orderQuantityTextbox = new JTextField("", 10);
	     constraints.gridx = 0;
	  	constraints.gridy = y;

	  	 setStyle(orderQuantityLabel);
	     contentPane.add(orderQuantityLabel, constraints);  
	     constraints.gridx = 1;
	  	constraints.gridy = y;
	     contentPane.add(orderQuantityTextbox, constraints);  
	     y++;
	     
	// Fraud Hold
	     Label fraudHoldLabel = new Label("Enter Fraud Hold Y/N ?");
	     final JTextField fraudInputTextbox = new JTextField("", 10);
	     constraints.gridx = 0;
	  	constraints.gridy = y;

	  	setStyle(fraudHoldLabel);
	     contentPane.add(fraudHoldLabel, constraints);  
	     constraints.gridx = 1;
	  	constraints.gridy = y;
	     contentPane.add(fraudInputTextbox, constraints);  
	     y++;
	     
	//ISCompilant
	     Label compliantLabel = new Label("Enter IS_COMPLIANT Hold Y/N ?");
	     final JTextField compliantInputTextbox = new JTextField("", 10);
	     constraints.gridx = 0;
	  	constraints.gridy = y;
	  	setStyle(compliantLabel);
	     contentPane.add(compliantLabel, constraints);  
	     constraints.gridx = 1;
	  	constraints.gridy = y;
	     contentPane.add(compliantInputTextbox, constraints);  
	     y++;
	     
		    createOrder.addActionListener(
					new ActionListener(){
						public void actionPerformed( ActionEvent e){ 
							createOrder.setEnabled(false);
							//close();
							GLOBAL.numberOfOrdersCount =  Integer.valueOf(numberOfOrderText.getText());
							System.out.println("Number of Orders Required" + GLOBAL.numberOfOrdersCount);
							  try {
			                    	if (orgInputTextbox.getText().trim().length()> 0) {
			                    		GLOBAL.ORG_ID =db.getOrgId(orgInputTextbox.getText());
			                    	}
			                    	
			                    	if (orgTypeInputTextbox.getText().trim().length()> 0) {
			                    		GLOBAL.order_Type_Id = db.getOrderTypeId((orgInputTextbox.getText()));
			                    	}
			                    	
			                    	if (skuInputTextbox.getText().trim().length()> 0) {
			                    		String skuItemArr[] = skuInputTextbox.getText().split(",");
			                    		for (String sku : skuItemArr) {
			                    			GLOBAL.skuItemList.add(sku);
			                    		}
			                    		//GLOBAL.skuItemList.add(skuInputTextbox.getText());
			                    	}
			                    	if (paymentInputTextbox.getText().trim().length()> 0) {
			                    		GLOBAL.skuItemList.add(skuInputTextbox.getText());
			                    		GLOBAL.PAYMENT_TERM_ID = paymentTermIdList.get(Integer.valueOf(paymentInputTextbox.getText()));
			                    	}
			                    	
			                    	GLOBAL.FRAUD_HOLD =  fraudInputTextbox.getText().toUpperCase();
			                    	GLOBAL.IS_COMPLIANT =  compliantInputTextbox.getText().toUpperCase();
			                    	GLOBAL.ORDERED_QUANTITY = orderQuantityTextbox.getText();
									String skudescription = "No SKU Items are : " + GLOBAL.skuItemList.size() + "\n";
						       		for (String skuItem: GLOBAL.skuItemList ) {
						       			skudescription =  skudescription + " Sku Item : " + skuItem + "\t";
									}
						       		String ordereCreationDetails = "INSERTING INTO INT1/INT2 JOB WITH FOLLOWING DETAILS: " + "\n Org Id :" + GLOBAL.ORG_ID + 
							       		"\n Order Number : " + GLOBAL.ORDER_NUMBER
						   				+"\n Order Type : " + GLOBAL.order_Type_Id  +
						   				"\n ORDERED_QUANTITY : " + GLOBAL.ORDERED_QUANTITY + 
						   				"\n Payment Term Id : " + GLOBAL.PAYMENT_TERM_ID  + 
						   				"\n" + skudescription + 
						   				"\n Fraud Hold : " + GLOBAL.FRAUD_HOLD +
						   				"\n IS_COMPLIANT : " + GLOBAL.IS_COMPLIANT + "\n";
						       		log.info(ordereCreationDetails);
						       		JButton o = (JButton)e.getSource();
						       		
						       		System.out.println("Button trigger : " + o.getName());
						       		GLOBAL.ExecuteWSDL  = true;
						       		
						       		System.out.println("Done with GUI");
						       		//JOptionPane.showMessageDialog(frame, "Order creation using WSDL");
						       	 //((JFrame) frame).dispose();
						       		//GLOBAL.ExecuteWSDL = true;
						       	return;
						       //	System.exit(0);
					       		//log.info(ordereCreationDetails);
								} catch (ClassNotFoundException e1) {
									// TODO Auto-generated catch block
									e1.printStackTrace();
								} catch (IOException e1) {
									// TODO Auto-generated catch block
									e1.printStackTrace();
								} catch (SQLException e4) {
									// TODO Auto-generated catch block
									e4.printStackTrace();
								}

						}
					}
				);
		    y++;
		    constraints.gridx = 0;
		  	constraints.gridy = y;
		  	constraints.anchor = GridBagConstraints.CENTER;
	  	
		   // contentPane.add(createOrder, constraints);
	     
		    frame.add(contentPane);
		    frame.add(createOrder, BorderLayout.SOUTH);
		    frame.setSize(500, 700);
		    frame.setLocationRelativeTo(null);
		    frame.setVisible(true);
		  }

		private static void setStyle(Component component) {
			Font font = new Font("Verdana", Font.BOLD, 12);
		    component.setFont(font);
		    component.setForeground(Color.BLUE);
		}
		
		public static boolean excuteOrNot(String theMessage) {
		    int result = JOptionPane.showConfirmDialog((Component) null, theMessage,
		        "alert", JOptionPane.OK_CANCEL_OPTION);
		   // GLOBAL.ExecuteWSDL  = true;
		    if(result == 0) {
		    	GLOBAL.ExecuteWSDL = true;
		    	createOrder.setEnabled(true);
		    	close();
		    	//execute();
		    	return true;
		    } else  if (result == 2){
		    	GLOBAL.ExecuteWSDL = false;
		    	close();
		    	return false;
		    }
		    //popup(result + "");
		    
		    return false;
		  }
}