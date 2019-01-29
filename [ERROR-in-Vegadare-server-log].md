as_1  | 13:09:41,638 INFO  [se.nrm.dina.vegacenter.client.controller.Navigate] (default task-24) path : /faces/pages/secure/workflow/stepfour.xhtml
as_1  | 13:09:41,674 SEVERE [javax.enterprise.resource.webcontainer.jsf.context] (default task-25) java.lang.IndexOutOfBoundsException: Index: 0, Size: 0
as_1  | 	at java.util.ArrayList.rangeCheck(ArrayList.java:653)
as_1  | 	at java.util.ArrayList.get(ArrayList.java:429)
as_1  | 	at javax.faces.component.AttachedObjectListHolder.restoreState(AttachedObjectListHolder.java:166)
as_1  | (57%)   at javax.faces.component.UIComponentBase.restoreState(UIComponentBase.java:1612)
as_1  | 	at com.sun.faces.application.view.FaceletPartialStateManagementStrategy$2.visit(FaceletPartialStateManagementStrategy.java:379)
as_1  | 	at com.sun.faces.component.visit.FullVisitContext.invokeVisitCallback(FullVisitContext.java:151)
as_1  | 	at javax.faces.component.UIComponent.visitTree(UIComponent.java:1689)
as_1  | 	at javax.faces.component.UIComponent.visitTree(UIComponent.java:1700)
as_1  | 	at javax.faces.component.UIComponent.visitTree(UIComponent.java:1700)
as_1  | 	at javax.faces.component.UIForm.visitTree(UIForm.java:362)
as_1  | 	at javax.faces.component.UIComponent.visitTree(UIComponent.java:1700)
as_1  | 	at javax.faces.component.UIComponent.visitTree(UIComponent.java:1700)
as_1  | 	at javax.faces.component.UIComponent.visitTree(UIComponent.java:1700)
as_1  | 	at com.sun.faces.application.view.FaceletPartialStateManagementStrategy.restoreView(FaceletPartialStateManagementStrategy.java:366)
as_1  | 	at com.sun.faces.application.StateManagerImpl.restoreView(StateManagerImpl.java:138)
as_1  | 	at com.sun.faces.application.view.ViewHandlingStrategy.restoreView(ViewHandlingStrategy.java:123)
as_1  | 	at com.sun.faces.application.view.FaceletViewHandlingStrategy.restoreView(FaceletViewHandlingStrategy.java:591)
as_1  | 	at com.sun.faces.application.view.MultiViewHandler.restoreView(MultiViewHandler.java:151)
as_1  | 	at javax.faces.application.ViewHandlerWrapper.restoreView(ViewHandlerWrapper.java:353)
as_1  | 	at javax.faces.application.ViewHandlerWrapper.restoreView(ViewHandlerWrapper.java:353)
as_1  | 	at javax.faces.application.ViewHandlerWrapper.restoreView(ViewHandlerWrapper.java:353)
as_1  | 	at com.sun.faces.lifecycle.RestoreViewPhase.execute(RestoreViewPhase.java:199)
as_1  | 	at com.sun.faces.lifecycle.Phase.doPhase(Phase.java:101)
as_1  | 	at com.sun.faces.lifecycle.RestoreViewPhase.doPhase(RestoreViewPhase.java:123)
as_1  | 	at com.sun.faces.lifecycle.LifecycleImpl.execute(LifecycleImpl.java:198)
as_1  | 	at javax.faces.webapp.FacesServlet.service(FacesServlet.java:658)
as_1  | 	at io.undertow.servlet.handlers.ServletHandler.handleRequest(ServletHandler.java:86)
as_1  | 	at io.undertow.servlet.handlers.security.ServletSecurityRoleHandler.handleRequest(ServletSecurityRoleHandler.java:62)
as_1  | 	at io.undertow.servlet.handlers.ServletDispatchingHandler.handleRequest(ServletDispatchingHandler.java:36)
as_1  | 	at org.wildfly.extension.undertow.security.SecurityContextAssociationHandler.handleRequest(SecurityContextAssociationHandler.java:78)
as_1  | (58%)   at io.undertow.server.handlers.PredicateHandler.handleRequest(PredicateHandler.java:43)
as_1  | 	at io.undertow.servlet.handlers.security.SSLInformationAssociationHandler.handleRequest(SSLInformationAssociationHandler.java:131)
as_1  | 	at io.undertow.servlet.handlers.security.ServletAuthenticationCallHandler.handleRequest(ServletAuthenticationCallHandler.java:57)
as_1  | 	at io.undertow.server.handlers.DisableCacheHandler.handleRequest(DisableCacheHandler.java:33)
as_1  | 	at io.undertow.server.handlers.PredicateHandler.handleRequest(PredicateHandler.java:43)
as_1  | 	at io.undertow.security.handlers.AuthenticationConstraintHandler.handleRequest(AuthenticationConstraintHandler.java:51)
as_1  | 	at io.undertow.security.handlers.AbstractConfidentialityHandler.handleRequest(AbstractConfidentialityHandler.java:46)
as_1  | 	at io.undertow.servlet.handlers.security.ServletConfidentialityConstraintHandler.handleRequest(ServletConfidentialityConstraintHandler.java:64)
as_1  | 	at io.undertow.servlet.handlers.security.ServletSecurityConstraintHandler.handleRequest(ServletSecurityConstraintHandler.java:56)
as_1  | 	at io.undertow.security.handlers.AuthenticationMechanismsHandler.handleRequest(AuthenticationMechanismsHandler.java:58)
as_1  | 	at io.undertow.servlet.handlers.security.CachedAuthenticatedSessionHandler.handleRequest(CachedAuthenticatedSessionHandler.java:72)
as_1  | 	at io.undertow.security.handlers.NotificationReceiverHandler.handleRequest(NotificationReceiverHandler.java:50)
as_1  | 	at io.undertow.security.handlers.SecurityInitialHandler.handleRequest(SecurityInitialHandler.java:76)
as_1  | 	at io.undertow.server.handlers.PredicateHandler.handleRequest(PredicateHandler.java:43)
as_1  | 	at org.wildfly.extension.undertow.security.jacc.JACCContextIdHandler.handleRequest(JACCContextIdHandler.java:61)
as_1  | 	at io.undertow.server.handlers.PredicateHandler.handleRequest(PredicateHandler.java:43)
as_1  | 	at io.undertow.server.handlers.PredicateHandler.handleRequest(PredicateHandler.java:43)
as_1  | 	at io.undertow.servlet.handlers.ServletInitialHandler.handleFirstRequest(ServletInitialHandler.java:282)
as_1  | 	at io.undertow.servlet.handlers.ServletInitialHandler.dispatchRequest(ServletInitialHandler.java:261)
as_1  | 	at io.undertow.servlet.handlers.ServletInitialHandler.access$000(ServletInitialHandler.java:80)
as_1  | 	at io.undertow.servlet.handlers.ServletInitialHandler$1.handleRequest(ServletInitialHandler.java:172)
as_1  | 	at io.undertow.server.Connectors.executeRootHandler(Connectors.java:199)
as_1  | 	at io.undertow.server.HttpServerExchange$1.run(HttpServerExchange.java:774)
as_1  | 	at java.util.concurrent.ThreadPoolExecutor.runWorker(ThreadPoolExecutor.java:1149)
as_1  | 	at java.util.concurrent.ThreadPoolExecutor$Worker.run(ThreadPoolExecutor.java:624)
as_1  | 	at java.lang.Thread.run(Thread.java:748)
as_1  | 
as_1  | 13:09:47,946 INFO  [se.nrm.dina.vegacenter.client.controller.RegisterRun] (default task-27) onToggle : addObjectPanel
as_1  | 13:09:51,810 INFO  [se.nrm.dina.vegacenter.client.controller.RegisterRun] (default task-28) addobject : VO000006
as_1  | 13:09:55,981 INFO  [se.nrm.dina.vegacenter.client.controller.Navigate] (default task-29) gotoStepFour
as_1  | 13:09:55,981 INFO  [se.nrm.dina.vegacenter.client.controller.Navigate] (default task-29) path : /faces/pages/secure/workflow/stepfour.xhtml
as_1  | 13:09:57,884 INFO  [se.nrm.dina.vegacenter.client.controller.Navigate] (default task-31) saveRun
as_1  | 13:09:57,885 INFO  [se.nrm.dina.vegacenter.client.controller.RegisterRun] (default task-31) submitRun : various
as_1  | 13:09:57,885 INFO  [se.nrm.dina.vegacenter.client.controller.RegisterRun] (default task-31) loggedinUser : User: [admin admin]
as_1  | 13:09:57,888 INFO  [se.nrm.dina.vegacenter.client.restservice.RestClient] (default task-31) registerRun : se.nrm.dina.vegacenter.client.vo.Run@320ff99
as_1  | 13:09:57,938 INFO  [se.nrm.dina.vegadare.services.VegadareService] (default task-32) postRuns
as_1  | 13:09:57,940 INFO  [se.nrm.dina.vegacenter.logic.VegacenterLogic] (default task-32) createRun
as_1  | 13:09:57,977 INFO  [se.nrm.dina.vegacenter.logic.VegacenterLogic] (default task-32) zipDirectory : Jan 29, 2018 at 10.14.26 -- Attom
as_1  | 13:10:11,144 INFO  [se.nrm.dina.vegacenter.logic.mediaservice.MediaServer] (default task-32) saveZipFileToMediaServer : /media/real-vegadare/vegadare-share/zipfiles/Jan 29, 2018 at 10.14.26.
zip -- admin
as_1  | 13:10:13,028 ERROR [org.jboss.as.ejb3.invocation] (default task-32) WFLYEJB0034: EJB Invocation failed on component MediaServer for method public java.lang.String se.nrm.dina.vegacenter.log
ic.mediaservice.MediaServer.saveZipFileToMediaServer(java.lang.String,se.nrm.dina.vegacenter.datasource.entities.Vegauser): javax.ejb.EJBTransactionRolledbackException: WFLYEJB0457: Unexpected Error
as_1  | 	at org.jboss.as.ejb3.tx.CMTTxInterceptor.handleInCallerTx(CMTTxInterceptor.java:153)
as_1  | 	at org.jboss.as.ejb3.tx.CMTTxInterceptor.invokeInCallerTx(CMTTxInterceptor.java:256)
as_1  | 	at org.jboss.as.ejb3.tx.CMTTxInterceptor.required(CMTTxInterceptor.java:329)
as_1  | 	at org.jboss.as.ejb3.tx.CMTTxInterceptor.processInvocation(CMTTxInterceptor.java:239)
as_1  | 	at org.jboss.invocation.InterceptorContext.proceed(InterceptorContext.java:340)
as_1  | 	at org.jboss.as.ejb3.component.interceptors.CurrentInvocationContextInterceptor.processInvocation(CurrentInvocationContextInterceptor.java:41)
as_1  | 	at org.jboss.invocation.InterceptorContext.proceed(InterceptorContext.java:340)
as_1  | 	at org.jboss.as.ejb3.component.invocationmetrics.WaitTimeInterceptor.processInvocation(WaitTimeInterceptor.java:43)
as_1  | 	at org.jboss.invocation.InterceptorContext.proceed(InterceptorContext.java:340)
as_1  | 	at org.jboss.as.ejb3.security.SecurityContextInterceptor.processInvocation(SecurityContextInterceptor.java:100)
as_1  | 	at org.jboss.invocation.InterceptorContext.proceed(InterceptorContext.java:340)
as_1  | 	at org.jboss.as.ejb3.component.interceptors.ShutDownInterceptorFactory$1.processInvocation(ShutDownInterceptorFactory.java:64)
