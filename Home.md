# Dependencies extractors
The classes that deal this type of tasks are
1. **org.burningwave.tools.dependencies.Capturer**
2. **org.burningwave.tools.dependencies.TwoPassCapturer)
This component takes care of extracting and saving in a given path, only the classes and resources used by an application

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
