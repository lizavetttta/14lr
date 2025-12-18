import javax.swing.*;
import javax.swing.tree.*;
import org.w3c.dom.*;
import javax.xml.parsers.*;
import java.io.*;
import java.awt.*;

public class MiniXMLViewer extends JFrame {
    
    private JTree tree;
    
    public MiniXMLViewer() {
        setTitle("XML Viewer");
        setSize(600, 500);
        setDefaultCloseOperation(EXIT_ON_CLOSE);
        
        JMenuBar mb = new JMenuBar();
        JMenu file = new JMenu("File");
        JMenuItem open = new JMenuItem("Open XML");
        open.addActionListener(e -> openFile());
        file.add(open);
        mb.add(file);
        setJMenuBar(mb);
        
        DefaultMutableTreeNode root = new DefaultMutableTreeNode("XML Tree");
        tree = new JTree(root);
        add(new JScrollPane(tree));
        
        setVisible(true);
    }
    
    void openFile() {
        JFileChooser fc = new JFileChooser();
        if (fc.showOpenDialog(this) == JFileChooser.APPROVE_OPTION) {
            parseXML(fc.getSelectedFile());
        }
    }
    
    void parseXML(File file) {
        try {
            DocumentBuilder db = DocumentBuilderFactory.newInstance().newDocumentBuilder();
            Document doc = db.parse(file);
            doc.getDocumentElement().normalize();
            
            DefaultMutableTreeNode root = new DefaultMutableTreeNode(
                doc.getDocumentElement().getNodeName());
            
            buildTree(doc.getDocumentElement(), root);
            
            tree.setModel(new DefaultTreeModel(root));
            
        } catch (Exception e) {
            JOptionPane.showMessageDialog(this, "Error: " + e.getMessage());
        }
    }
    
    void buildTree(Node node, DefaultMutableTreeNode treeNode) {
        if (node.getNodeType() == Node.ELEMENT_NODE) {
            DefaultMutableTreeNode child = new DefaultMutableTreeNode(node.getNodeName());
            treeNode.add(child);
            
            NodeList list = node.getChildNodes();
            for (int i = 0; i < list.getLength(); i++) {
                buildTree(list.item(i), child);
            }
        }
    }
    
    public static void main(String[] args) {
        new MiniXMLViewer();
    }
}
