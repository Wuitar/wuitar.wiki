 public static <T extends IXmlConfBeanArray> T applySqlXmlToBean(final Class<T> clazz, final SQLXML xmlObject)
            throws IntrospectionException, SQLException, IOException, SAXException {

        final BeanReader reader = new BeanReader();
        reader.registerBeanClass(clazz);
        return getInputStreamAsObject(reader, xmlObject);
    }

    /**
     * BeanReaderクラスインスタンス、SQLXMLクラスインスタンスからXML用Bean配列クラスインスタンスを取得する
     * 
     * @param reader    BeanReaderクラスインスタンス
     * @param xmlObject SQLXMLクラスインスタンス
     * @return XML用Bean配列クラスインスタンス
     * @throws SQLException SQL例外
     * @throws IOException  IO例外
     * @throws SAXException SAX例外
     * 
     */
    @SuppressWarnings("unchecked")
    private static <T> T getInputStreamAsObject(final BeanReader reader, final SQLXML xmlObject)
            throws SQLException, IOException, SAXException {

        final InputStream inputStream = xmlObject.getBinaryStream();
        final Object obj = reader.parse(inputStream);
        return (T) obj;
    }

    /**
     * 指定XML用Bean配列クラスオブジェクト、XML用Bean配列インタフェースからXML文字列を取得する  
     * 
     * @param clazz             XML用Bean配列クラスオブジェクト
     * @param iXmlConfBeanArray XML用Bean配列インタフェース
     * @return XML文字列
     * @throws JAXBException JAXB例外
     * 
     */
    public static <T> String applyBeanToString(final Class<T> clazz, final IXmlConfBeanArray iXmlConfBeanArray)
            throws JAXBException {

        final JAXBContext jc = JAXBContext.newInstance(clazz);
        final Marshaller marshaller = jc.createMarshaller();
        // XML形式に整形(先に下のXML定義除外設定を行うと後から整形ができない仕様)
        marshaller.setProperty(Marshaller.JAXB_FORMATTED_OUTPUT, Boolean.TRUE);
        // XML定義の除外設定 →付与したままDB登録すると、参照時XML定義が存在することでBeanReaderによりJavaBeanが生成できなくなる
        marshaller.setProperty(Marshaller.JAXB_FRAGMENT, Boolean.TRUE);
        final StringWriter sw = new StringWriter();
        // StringWriterにXML形式文字列を出力
        marshaller.marshal(iXmlConfBeanArray, sw);
        final String strXml = sw.toString();
        return strXml;
    }