# Dependencies extractors
By this functionality only the classes and resources strictly used by an application will extracted and stored in a specified path. At the end of the execution of the task, a script will be created in the destination path to run the application using the extracted classes. **The dependency extractors can also be used to run applications written with Java 8 on Java 9 and later**

The classes that deal the dependencies extraction
1. **org.burningwave.tools.dependencies.Capturer**
2. **org.burningwave.tools.dependencies.TwoPassCapturer**


```java
package com.mkyong;

import static org.burningwave.core.assembler.StaticComponentsContainer.ManagedLoggersRepository;
import static org.burningwave.core.assembler.StaticComponentsContainer.JVMInfo;

import java.util.ArrayList;
import java.util.Collection;
import java.util.Collections;
import java.util.List;

import org.burningwave.ManagedLogger;
import org.burningwave.core.Component;
import org.burningwave.core.assembler.ComponentContainer;
import org.burningwave.core.assembler.ComponentSupplier;
import org.burningwave.core.io.PathHelper;
import org.burningwave.tools.dependencies.Capturer.Result;
import org.burningwave.tools.dependencies.TwoPassCapturer;

public class DependenciesExtractor implements Component {
	
	
	public static void main(String[] args) throws Exception {
		long initialTime = System.currentTimeMillis();
		ComponentSupplier componentSupplier = ComponentContainer.getInstance();
		PathHelper pathHelper = componentSupplier.getPathHelper();
		Collection<String> paths = pathHelper.getPaths(PathHelper.MAIN_CLASS_PATHS, PathHelper.MAIN_CLASS_PATHS_EXTENSION);
		if (JVMInfo.getVersion() > 8) {
			paths.addAll(pathHelper.loadPaths("dependencies-capturer.additional-resources-path", "//${system.properties:java.home}/../1.8.0_172/jre/lib//children:.*\\.jar"));
		}
		List<String> _paths = new ArrayList<>(paths);
		Collections.sort(_paths);
		Result result = TwoPassCapturer.getInstance().captureAndStore(
			"com.mkyong.SpringBootWebApplication",
			paths,
			System.getProperty("user.home") + "/Desktop/dependencies",
			true,
			0L
		);
		result.waitForTaskEnding();
		ManagedLoggersRepository.logInfo(DependenciesExtractor.class, "Elapsed time: " + getFormattedDifferenceOfMillis(System.currentTimeMillis(), initialTime));
	}
	
	private static String getFormattedDifferenceOfMillis(long value1, long value2) {
		String valueFormatted = String.format("%04d", (value1 - value2));
		return valueFormatted.substring(0, valueFormatted.length() - 3) + "," + valueFormatted.substring(valueFormatted.length() -3);
	}

}
```
