* pom.xml 추가
  [출처] [84/29]공공 데이터 포털 이용하기 ( JSON 데이터 가져오기 ) (비공개 카페)

	    <!-- Jackson2 ( JSON 으로 데이터 변환. VO -> JSON으로 변환 ) -->
		<dependency>
			<groupId>com.fasterxml.jackson.core</groupId>
			<artifactId>jackson-databind</artifactId>
			<version>2.9.4</version>
		</dependency>	    
	
	    <!-- JSON 으로 데이터 파싱하기(데이터를 짤라오기) -->
		<dependency>
    		<groupId>com.googlecode.json-simple</groupId>
    		<artifactId>json-simple</artifactId>
    		<version>1.1.1</version>
		</dependency>

*Controller 추가
package com.jungbo.view;

import java.io.BufferedReader;
import java.io.InputStreamReader;
import java.net.HttpURLConnection;
import java.net.URL;
import java.net.URLEncoder;
import java.util.ArrayList;
import java.util.List;

import org.json.simple.JSONArray;
import org.json.simple.JSONObject;
import org.json.simple.parser.JSONParser;
import org.springframework.stereotype.Controller;
import org.springframework.ui.Model;
import org.springframework.web.bind.annotation.RequestMapping;

import com.jungbo.biz.electric.PublicApiVO;


// 인증키값 
// 9fUhHWkn8J23BGz8obUfEF6zSihn8D%2F0juIFYW5quBlH9Ln9LwBqnYYPTpgVjGFvuOxz1s5Yqpmj6YYxEzanQw%3D%3D

@Controller
public class JsonController {
	
	   @RequestMapping("companyJSON.do")
       String apiExplorer() throws Exception {
		   
        StringBuilder urlBuilder = new StringBuilder("http://apis.data.go.kr/6300000/openapi2022/festv/getfestv"); /*URL*/
        urlBuilder.append("?" + URLEncoder.encode("serviceKey","UTF-8") + "=RWyAoii88WxQIMogMMdIe9SVHTDSmtw2%2BSCiee%2BQu03ny8Pdlk%2BzZH96sX1I6A9IbQ2vrNIso5mpxoAoL8jSQA%3D%3D"); /*Service Key*/
        urlBuilder.append("&" + URLEncoder.encode("returnType","UTF-8") + "=" + URLEncoder.encode("json", "UTF-8")); /*xml 또는 json*/
        urlBuilder.append("&" + URLEncoder.encode("numOfRows","UTF-8") + "=" + URLEncoder.encode("13", "UTF-8")); /*한 페이지 결과 수(조회 날짜로 검색 시 사용 안함)*/
        urlBuilder.append("&" + URLEncoder.encode("pageNo","UTF-8") + "=" + URLEncoder.encode("1", "UTF-8")); /*페이지번호(조회 날짜로 검색 시 사용 안함)*/
        URL url = new URL(urlBuilder.toString());
        HttpURLConnection conn = (HttpURLConnection) url.openConnection();
        conn.setRequestMethod("GET");
        conn.setRequestProperty("Content-type", "application/json");
        
        System.out.println("Response code: " + conn.getResponseCode());
        
        BufferedReader rd;
        if(conn.getResponseCode() >= 200 && conn.getResponseCode() <= 300) {
            rd = new BufferedReader(new InputStreamReader(conn.getInputStream()));
        } else {
            rd = new BufferedReader(new InputStreamReader(conn.getErrorStream()));
        }
        StringBuilder sb = new StringBuilder();
        String line;
        while ((line = rd.readLine()) != null) {
            sb.append(line);
        }
        rd.close();
        conn.disconnect();
       
        System.out.println(sb);

         try {
        	 
            JSONParser jsonParser = new JSONParser();
             
            //  JSON 데이터 예제 
            // {"response":{"body":{"totalCount":20,"items":[{"imageUrl4":"https:a.png","informCode":"PM10",
            
            // JSON데이터를 넣어 JSON Object 로 만들어 준다.
            JSONObject jsonObject = (JSONObject) jsonParser.parse(sb.toString());
            JSONObject response = (JSONObject) jsonObject.get("response"); 
            JSONObject body = (JSONObject) response.get("body");
            
            // items의 배열을 추출
            JSONArray InfoArray = (JSONArray) body.get("items");
 
            System.out.println("* items *");
 
            for(int i=0; i< InfoArray.size(); i++){
 
                System.out.println("=items_"+i+" ===========================================");
                 
                //배열 안에 있는것도 JSON형식 이기 때문에 JSON Object 로 추출
                JSONObject object = (JSONObject) InfoArray.get(i);
                 
                //JSON name으로 추출 => API가 다를 경우 필드를 변경해야 함
                System.out.println("Info: festvNm==>"+object.get("festvNm"));
                System.out.println("Info: festvSumm==>"+object.get("festvSumm"));
                System.out.println("Info: festvAddr==>"+object.get("festvAddr"));
                
                
//                *festvNm	      string 축제명
//                *festvSumm    string 축제 요약
//                festvTpic	      string 축제 주제
//                festvPrid	      string 축제 기간
//                festvPlcNm    string 축제장소 명
//                festvHostNm  string 축제 주최 명
//                svorgnNm     string 주관기관 명
//                festvZip	      string 축제 우편번호
//                *festvAddr      string 축제 주소
//                festvDtlAddr  string 축제 상세 주소
//                refadNo	     string 문의처 번호
//                hmpgAddr    string 홈페이지 주소

            } 
    
        } catch (Exception e) {
            // TODO Auto-generated catch block
            e.printStackTrace();
        }
		return "index.jsp";
        
    }
	   
	   @RequestMapping("oasJSON.do")
	   String oasApiExplorer(PublicApiVO vo, Model model) throws Exception {
		   System.out.println("=====> oasJSON.do : 시작!");
//         http://api.odcloud.kr/api/15068978/v1/uddi:41f65320-6d5b-4e6e-8276-d3d5bf9b9bb8
//		   ?page=1
//		   &perPage=10
//		   &serviceKey=RWyAoii88WxQIMogMMdIe9SVHTDSmtw2%2BSCiee%2BQu03ny8Pdlk%2BzZH96sX1I6A9IbQ2vrNIso5mpxoAoL8jSQA%3D%3D
		   
		   
//		   http://api.odcloud.kr/api/15068978/v1/uddi:41f65320-6d5b-4e6e-8276-d3d5bf9b9bb8
//		   ?page=1
//		   &perPage=10
//		   &serviceKey=RWyAoii88WxQIMogMMdIe9SVHTDSmtw2%2BSCiee%2BQu03ny8Pdlk%2BzZH96sX1I6A9IbQ2vrNIso5mpxoAoL8jSQA%3D%3D
	        StringBuilder urlBuilder = new StringBuilder("http://api.odcloud.kr/api/15068978/v1/uddi:41f65320-6d5b-4e6e-8276-d3d5bf9b9bb8"); /*URL*/
	        urlBuilder.append("?" + URLEncoder.encode("page","UTF-8") + "=" + URLEncoder.encode("1", "UTF-8")); /*한 페이지 결과 수(조회 날짜로 검색 시 사용 안함)*/
	        urlBuilder.append("&" + URLEncoder.encode("perPage","UTF-8") + "=" + URLEncoder.encode("135", "UTF-8")); /*페이지번호(조회 날짜로 검색 시 사용 안함)*/	        
	        urlBuilder.append("&" + URLEncoder.encode("serviceKey","UTF-8") + "=RWyAoii88WxQIMogMMdIe9SVHTDSmtw2%2BSCiee%2BQu03ny8Pdlk%2BzZH96sX1I6A9IbQ2vrNIso5mpxoAoL8jSQA%3D%3D"); /*Service Key*/
	        
	        URL url = new URL(urlBuilder.toString());
	        HttpURLConnection conn = (HttpURLConnection) url.openConnection();
	        conn.setRequestMethod("GET");
	        conn.setRequestProperty("Content-type", "application/json");
	        
	        System.out.println("Response code: " + conn.getResponseCode());
	        
	        BufferedReader rd;
	        if(conn.getResponseCode() >= 200 && conn.getResponseCode() <= 300) {
	            rd = new BufferedReader(new InputStreamReader(conn.getInputStream()));
	        } else {
	            rd = new BufferedReader(new InputStreamReader(conn.getErrorStream()));
	        }
	        StringBuilder sb = new StringBuilder();
	        String line;
	        while ((line = rd.readLine()) != null) {
	            sb.append(line);
	        }
	        rd.close();
	        conn.disconnect();
	       
	        System.out.println("=====> sb : " + sb);

	         try {
	        	 
	            JSONParser jsonParser = new JSONParser();
	             
	            //  JSON 데이터 예제 
	            // {"response":{"body":{"totalCount":20,"items":[{"imageUrl4":"https:a.png","informCode":"PM10",
	            
	            // JSON데이터를 넣어 JSON Object 로 만들어 준다.
	            JSONObject jsonObject = (JSONObject) jsonParser.parse(sb.toString());
	            //아래 사용 안함
	            //JSONObject response = (JSONObject) jsonObject.get("response"); 
	            //JSONObject body = (JSONObject) response.get("body");
	            
	            // items의 배열을 추출
	            JSONArray InfoArray = (JSONArray) jsonObject.get("data");
	 
	            System.out.println("* data *");
	 
	            List<PublicApiVO> li = new ArrayList<PublicApiVO>();
	            
	            for(int i=0; i< InfoArray.size(); i++){
	            	
	                System.out.println("=items_"+i+" ===========================================");
	                 
	                //배열 안에 있는것도 JSON형식 이기 때문에 JSON Object 로 추출
	                JSONObject object = (JSONObject) InfoArray.get(i);
	                 
	                //JSON name으로 추출 => API가 다를 경우 필드를 변경해야 함
	                System.out.println("Info: festvNm==>"+object.get("대표메일"));
	                System.out.println("Info: festvSumm==>"+object.get("대학명"));
	                System.out.println("Info: festvAddr==>"+object.get("영문명"));
	                System.out.println("Info: festvAddr==>"+object.get("전화"));
	                System.out.println("Info: festvAddr==>"+object.get("주소"));
	                System.out.println("Info: festvAddr==>"+object.get("지역"));
	                System.out.println("Info: festvAddr==>"+object.get("팩스"));
	                System.out.println("Info: festvAddr==>"+object.get("홈페이지"));
	        		
	       		 PublicApiVO m = new PublicApiVO();
	       		 m.setEmail((String) object.get("대표메일")); 
	       		 m.setName((String) object.get("대학명"));
	       		 m.setEname((String) object.get("영문명"));
	       		 m.setPhone((String) object.get("전화"));
	       		 li.add(m);
	            } 
	       		//System.out.println("===>Controller :" + li.size());
	       		model.addAttribute("li", li);
	    
	        } catch (Exception e) {
	            e.printStackTrace();
	        }
	         
			return "/electric/public_api1.jsp";
	   }
}