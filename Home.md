Welcome to the public-class-convert wiki!
package com.chinaredstar.p_tx_promotion_backend.service.convert;

import java.lang.reflect.InvocationTargetException;
import java.util.ArrayList;
import java.util.List;

import org.apache.commons.beanutils.BeanUtils;
import org.springframework.stereotype.Component;

@Component
public class ConverService {
	/**
	 * 通用转换方法,源对象,目标对象
	 */	
	public <T,V> List<V> pubCopy(List<T> sourceObj, Class<V> targetObj){
		List<V> l = new ArrayList<>();
		try {
		for (T t : sourceObj) {
			V v = newTclass(targetObj);
			BeanUtils.copyProperties(v, t);
			l.add(v);
		}
		
		} catch (IllegalAccessException e) {
			e.printStackTrace();
		} catch (InvocationTargetException e) {
			e.printStackTrace();
		}
		
		return l;
	}
	
	public <V> V newTclass(Class<V> clazz){
		V v = null;
		try {
			v = clazz.newInstance();
		} catch (InstantiationException e) {
			e.printStackTrace();
		} catch (IllegalAccessException e) {
			e.printStackTrace();
		}
		return v;
	}
	
	
	
}
