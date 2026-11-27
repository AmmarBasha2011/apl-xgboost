# مكتبة xgboost للغة APL

كلمات عربية للغة APL تلف xgboost, xgboost.callback, xgboost.collective, xgboost.compat, xgboost.config, xgboost.core, xgboost.data, xgboost.federated, xgboost.interpret, xgboost.libpath, xgboost.objective, xgboost.plotting, xgboost.sklearn, xgboost.tracker, xgboost.training.

## التثبيت

```
عمار مكتبة تحميل xgboost
```

أو من داخل مشروعك:

```apl
استورد xgboost
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها xgboost، xgboost.callback، xgboost.collective، xgboost.compat، xgboost.config، xgboost.core، xgboost.data، xgboost.federated، xgboost.interpret، xgboost.libpath، xgboost.objective، xgboost.plotting، xgboost.sklearn، xgboost.tracker، xgboost.training، فلازم تكون متسطبة:

```
pip install xgboost xgboost.callback xgboost.collective xgboost.compat xgboost.config xgboost.core xgboost.data xgboost.federated xgboost.interpret xgboost.libpath xgboost.objective xgboost.plotting xgboost.sklearn xgboost.tracker xgboost.training
```

## الكلمات اللي بتضيفها

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `إكس_جي_بوست_إعداد_إعداد_دوك` | `xgboost.config.config_doc` | دالة |
| `إكس_جي_بوست_إعداد_إعداد_كونتيكست` | `xgboost.config.config_context` | دالة |
| `إكس_جي_بوست_إعداد_جلب_إعداد` | `xgboost.config.get_config` | دالة |
| `إكس_جي_بوست_إعداد_ضبط_إعداد` | `xgboost.config.set_config` | دالة |
| `إكس_جي_بوست_بلوتينج_إلى_جرافيز` | `xgboost.plotting.to_graphviz` | دالة |
| `إكس_جي_بوست_بلوتينج_بلوت_تري` | `xgboost.plotting.plot_tree` | دالة |
| `إكس_جي_بوست_بلوتينج_بلوت_يمبورتانك` | `xgboost.plotting.plot_importance` | دالة |
| `إكس_جي_بوست_بيانات_ارو_ترانسفورميد` | `xgboost.data.ArrowTransformed` | دالة |
| `إكس_جي_بوست_بيانات_بانداس_با_نوع` | `xgboost.data.pandas_pa_type` | دالة |
| `إكس_جي_بوست_بيانات_بانداس_ترانسفورم_بيانات` | `xgboost.data.pandas_transform_data` | دالة |
| `إكس_جي_بوست_بيانات_بانداس_ترانسفورميد` | `xgboost.data.PandasTransformed` | دالة |
| `إكس_جي_بوست_بيانات_بانداس_فيتور_معلومات` | `xgboost.data.pandas_feature_info` | دالة |
| `إكس_جي_بوست_بيانات_ترانسفورم_سيبي_سبارس` | `xgboost.data.transform_scipy_sparse` | دالة |
| `إكس_جي_بوست_بيانات_ديسباتش_بروكسي_ضبط_بيانات` | `xgboost.data.dispatch_proxy_set_data` | دالة |
| `إكس_جي_بوست_بيانات_ديسباتش_بيانات_باكيند` | `xgboost.data.dispatch_data_backend` | دالة |
| `إكس_جي_بوست_بيانات_ديسباتش_ميتا_باكيند` | `xgboost.data.dispatch_meta_backend` | دالة |
| `إكس_جي_بوست_بيانات_كودف_ترانسفورميد` | `xgboost.data.CudfTransformed` | دالة |
| `إكس_جي_بوست_بيانات_هل_با_يكست_دتيب` | `xgboost.data.is_pa_ext_dtype` | دالة |
| `إكس_جي_بوست_بيانات_هل_با_يكست_كاتيجوريكال_دتيب` | `xgboost.data.is_pa_ext_categorical_dtype` | دالة |
| `إكس_جي_بوست_بيانات_هل_بد_سبارس_دتيب` | `xgboost.data.is_pd_sparse_dtype` | دالة |
| `إكس_جي_بوست_بيانات_هل_بد_كات_دتيب` | `xgboost.data.is_pd_cat_dtype` | دالة |
| `إكس_جي_بوست_بيانات_هل_سيبي_كسر` | `xgboost.data.is_scipy_csr` | دالة |
| `إكس_جي_بوست_بيانات_هل_سيبي_كسك` | `xgboost.data.is_scipy_csc` | دالة |
| `إكس_جي_بوست_بيانات_هل_سيبي_كو` | `xgboost.data.is_scipy_coo` | دالة |
| `إكس_جي_بوست_بيانات_هل_عند_كودا` | `xgboost.data.is_on_cuda` | دالة |
| `إكس_جي_بوست_بيانات_هل_نولابل_دتيب` | `xgboost.data.is_nullable_dtype` | دالة |
| `إكس_جي_بوست_تراكير_جلب_فاميلي` | `xgboost.tracker.get_family` | دالة |
| `إكس_جي_بوست_تراكير_رابيت_تراكير` | `xgboost.tracker.RabitTracker` | دالة |
| `إكس_جي_بوست_تراكير_رابيت_تراكير_انتظار_فور` | `xgboost.tracker.RabitTracker.wait_for` | دالة |
| `إكس_جي_بوست_تراكير_رابيت_تراكير_بدء` | `xgboost.tracker.RabitTracker.start` | دالة |
| `إكس_جي_بوست_تراكير_رابيت_تراكير_فري` | `xgboost.tracker.RabitTracker.free` | دالة |
| `إكس_جي_بوست_تراكير_رابيت_تراكير_وركير_ارجس` | `xgboost.tracker.RabitTracker.worker_args` | دالة |
| `إكس_جي_بوست_ترينينج_CV_باك` | `xgboost.training.CVPack` | دالة |
| `إكس_جي_بوست_ترينينج_CV_باك_حدّث` | `xgboost.training.CVPack.update` | دالة |
| `إكس_جي_بوست_ترينينج_CV_باك_يفال` | `xgboost.training.CVPack.eval` | دالة |
| `إكس_جي_بوست_ترينينج_ترين` | `xgboost.training.train` | دالة |
| `إكس_جي_بوست_ترينينج_جراوبس_إلى_روس` | `xgboost.training.groups_to_rows` | دالة |
| `إكس_جي_بوست_ترينينج_كف` | `xgboost.training.cv` | دالة |
| `إكس_جي_بوست_ترينينج_مكجراوبفولد` | `xgboost.training.mkgroupfold` | دالة |
| `إكس_جي_بوست_ترينينج_مكنفولد` | `xgboost.training.mknfold` | دالة |
| `إكس_جي_بوست_رد_نداء_ترينينج_تشيك_بوينت` | `xgboost.callback.TrainingCheckPoint` | دالة |
| `إكس_جي_بوست_رد_نداء_ترينينج_تشيك_بوينت_بعد_يتيراتيون` | `xgboost.callback.TrainingCheckPoint.after_iteration` | دالة |
| `إكس_جي_بوست_رد_نداء_ترينينج_تشيك_بوينت_قبل_ترينينج` | `xgboost.callback.TrainingCheckPoint.before_training` | دالة |
| `إكس_جي_بوست_رد_نداء_ترينينج_رد_نداء` | `xgboost.callback.TrainingCallback` | دالة |
| `إكس_جي_بوست_رد_نداء_ترينينج_رد_نداء_بعد_ترينينج` | `xgboost.callback.TrainingCallback.after_training` | دالة |
| `إكس_جي_بوست_رد_نداء_ترينينج_رد_نداء_بعد_يتيراتيون` | `xgboost.callback.TrainingCallback.after_iteration` | دالة |
| `إكس_جي_بوست_رد_نداء_ترينينج_رد_نداء_قبل_ترينينج` | `xgboost.callback.TrainingCallback.before_training` | دالة |
| `إكس_جي_بوست_رد_نداء_ترينينج_رد_نداء_قبل_يتيراتيون` | `xgboost.callback.TrainingCallback.before_iteration` | دالة |
| `إكس_جي_بوست_رد_نداء_رد_نداء_كونتينير` | `xgboost.callback.CallbackContainer` | دالة |
| `إكس_جي_بوست_رد_نداء_رد_نداء_كونتينير_بعد_ترينينج` | `xgboost.callback.CallbackContainer.after_training` | دالة |
| `إكس_جي_بوست_رد_نداء_رد_نداء_كونتينير_بعد_يتيراتيون` | `xgboost.callback.CallbackContainer.after_iteration` | دالة |
| `إكس_جي_بوست_رد_نداء_رد_نداء_كونتينير_قبل_ترينينج` | `xgboost.callback.CallbackContainer.before_training` | دالة |
| `إكس_جي_بوست_رد_نداء_رد_نداء_كونتينير_قبل_يتيراتيون` | `xgboost.callback.CallbackContainer.before_iteration` | دالة |
| `إكس_جي_بوست_رد_نداء_ليرنينج_معدل_ستشيدولير` | `xgboost.callback.LearningRateScheduler` | دالة |
| `إكس_جي_بوست_رد_نداء_ليرنينج_معدل_ستشيدولير_بعد_يتيراتيون` | `xgboost.callback.LearningRateScheduler.after_iteration` | دالة |
| `إكس_جي_بوست_رد_نداء_يرلي_ستوبينج` | `xgboost.callback.EarlyStopping` | دالة |
| `إكس_جي_بوست_رد_نداء_يرلي_ستوبينج_بعد_ترينينج` | `xgboost.callback.EarlyStopping.after_training` | دالة |
| `إكس_جي_بوست_رد_نداء_يرلي_ستوبينج_بعد_يتيراتيون` | `xgboost.callback.EarlyStopping.after_iteration` | دالة |
| `إكس_جي_بوست_رد_نداء_يرلي_ستوبينج_قبل_ترينينج` | `xgboost.callback.EarlyStopping.before_training` | دالة |
| `إكس_جي_بوست_رد_نداء_يفالواتيون_مونيتور` | `xgboost.callback.EvaluationMonitor` | دالة |
| `إكس_جي_بوست_رد_نداء_يفالواتيون_مونيتور_بعد_ترينينج` | `xgboost.callback.EvaluationMonitor.after_training` | دالة |
| `إكس_جي_بوست_رد_نداء_يفالواتيون_مونيتور_بعد_يتيراتيون` | `xgboost.callback.EvaluationMonitor.after_iteration` | دالة |
| `إكس_جي_بوست_سكليرن_XGBRF_ريجريسور` | `xgboost.sklearn.XGBRFRegressor` | دالة |
| `إكس_جي_بوست_سكليرن_XGBRF_ريجريسور_جلب_كسجب_بارامس` | `xgboost.sklearn.XGBRFRegressor.get_xgb_params` | دالة |
| `إكس_جي_بوست_سكليرن_XGBRF_ريجريسور_جلب_نوم_بوستينج_راوندس` | `xgboost.sklearn.XGBRFRegressor.get_num_boosting_rounds` | دالة |
| `إكس_جي_بوست_سكليرن_XGBRF_ريجريسور_ضبط_بريديكت_ريكويست` | `xgboost.sklearn.XGBRFRegressor.set_predict_request` | دالة |
| `إكس_جي_بوست_سكليرن_XGBRF_ريجريسور_ضبط_سكور_ريكويست` | `xgboost.sklearn.XGBRFRegressor.set_score_request` | دالة |
| `إكس_جي_بوست_سكليرن_XGBRF_ريجريسور_ضبط_فيت_ريكويست` | `xgboost.sklearn.XGBRFRegressor.set_fit_request` | دالة |
| `إكس_جي_بوست_سكليرن_XGBRF_ريجريسور_فيت` | `xgboost.sklearn.XGBRFRegressor.fit` | دالة |
| `إكس_جي_بوست_سكليرن_XGBRF_كلاسيفير` | `xgboost.sklearn.XGBRFClassifier` | دالة |
| `إكس_جي_بوست_سكليرن_XGBRF_كلاسيفير_جلب_كسجب_بارامس` | `xgboost.sklearn.XGBRFClassifier.get_xgb_params` | دالة |
| `إكس_جي_بوست_سكليرن_XGBRF_كلاسيفير_جلب_نوم_بوستينج_راوندس` | `xgboost.sklearn.XGBRFClassifier.get_num_boosting_rounds` | دالة |
| `إكس_جي_بوست_سكليرن_XGBRF_كلاسيفير_ضبط_بريديكت_بروبا_ريكويست` | `xgboost.sklearn.XGBRFClassifier.set_predict_proba_request` | دالة |
| `إكس_جي_بوست_سكليرن_XGBRF_كلاسيفير_ضبط_بريديكت_ريكويست` | `xgboost.sklearn.XGBRFClassifier.set_predict_request` | دالة |
| `إكس_جي_بوست_سكليرن_XGBRF_كلاسيفير_ضبط_سكور_ريكويست` | `xgboost.sklearn.XGBRFClassifier.set_score_request` | دالة |
| `إكس_جي_بوست_سكليرن_XGBRF_كلاسيفير_ضبط_فيت_ريكويست` | `xgboost.sklearn.XGBRFClassifier.set_fit_request` | دالة |
| `إكس_جي_بوست_سكليرن_XGBRF_كلاسيفير_فيت` | `xgboost.sklearn.XGBRFClassifier.fit` | دالة |
| `إكس_جي_بوست_سكليرن_XGB_رانكير` | `xgboost.sklearn.XGBRanker` | دالة |
| `إكس_جي_بوست_سكليرن_XGB_رانكير_ابلي` | `xgboost.sklearn.XGBRanker.apply` | دالة |
| `إكس_جي_بوست_سكليرن_XGB_رانكير_بريديكت` | `xgboost.sklearn.XGBRanker.predict` | دالة |
| `إكس_جي_بوست_سكليرن_XGB_رانكير_سكور` | `xgboost.sklearn.XGBRanker.score` | دالة |
| `إكس_جي_بوست_سكليرن_XGB_رانكير_ضبط_بريديكت_ريكويست` | `xgboost.sklearn.XGBRanker.set_predict_request` | دالة |
| `إكس_جي_بوست_سكليرن_XGB_رانكير_ضبط_فيت_ريكويست` | `xgboost.sklearn.XGBRanker.set_fit_request` | دالة |
| `إكس_جي_بوست_سكليرن_XGB_رانكير_فيت` | `xgboost.sklearn.XGBRanker.fit` | دالة |
| `إكس_جي_بوست_سكليرن_XGB_رانكير_ميكس_ين` | `xgboost.sklearn.XGBRankerMixIn` | دالة |
| `إكس_جي_بوست_سكليرن_XGB_ريجريسور` | `xgboost.sklearn.XGBRegressor` | دالة |
| `إكس_جي_بوست_سكليرن_XGB_ريجريسور_ضبط_بريديكت_ريكويست` | `xgboost.sklearn.XGBRegressor.set_predict_request` | دالة |
| `إكس_جي_بوست_سكليرن_XGB_ريجريسور_ضبط_سكور_ريكويست` | `xgboost.sklearn.XGBRegressor.set_score_request` | دالة |
| `إكس_جي_بوست_سكليرن_XGB_ريجريسور_ضبط_فيت_ريكويست` | `xgboost.sklearn.XGBRegressor.set_fit_request` | دالة |
| `إكس_جي_بوست_سكليرن_XGB_ريجريسور_ميكس_ين` | `xgboost.sklearn.XGBRegressorMixIn` | دالة |
| `إكس_جي_بوست_سكليرن_XGB_كلاسيفير` | `xgboost.sklearn.XGBClassifier` | دالة |
| `إكس_جي_بوست_سكليرن_XGB_كلاسيفير_بريديكت` | `xgboost.sklearn.XGBClassifier.predict` | دالة |
| `إكس_جي_بوست_سكليرن_XGB_كلاسيفير_بريديكت_بروبا` | `xgboost.sklearn.XGBClassifier.predict_proba` | دالة |
| `إكس_جي_بوست_سكليرن_XGB_كلاسيفير_ضبط_بريديكت_بروبا_ريكويست` | `xgboost.sklearn.XGBClassifier.set_predict_proba_request` | دالة |
| `إكس_جي_بوست_سكليرن_XGB_كلاسيفير_ضبط_بريديكت_ريكويست` | `xgboost.sklearn.XGBClassifier.set_predict_request` | دالة |
| `إكس_جي_بوست_سكليرن_XGB_كلاسيفير_ضبط_سكور_ريكويست` | `xgboost.sklearn.XGBClassifier.set_score_request` | دالة |
| `إكس_جي_بوست_سكليرن_XGB_كلاسيفير_ضبط_فيت_ريكويست` | `xgboost.sklearn.XGBClassifier.set_fit_request` | دالة |
| `إكس_جي_بوست_سكليرن_XGB_كلاسيفير_فيت` | `xgboost.sklearn.XGBClassifier.fit` | دالة |
| `إكس_جي_بوست_سكليرن_XGB_كلاسيفير_ميكس_ين` | `xgboost.sklearn.XGBClassifierMixIn` | دالة |
| `إكس_جي_بوست_سكليرن_XGB_موديل` | `xgboost.sklearn.XGBModel` | دالة |
| `إكس_جي_بوست_سكليرن_XGB_موديل_ابلي` | `xgboost.sklearn.XGBModel.apply` | دالة |
| `إكس_جي_بوست_سكليرن_XGB_موديل_بريديكت` | `xgboost.sklearn.XGBModel.predict` | دالة |
| `إكس_جي_بوست_سكليرن_XGB_موديل_جلب_بارامس` | `xgboost.sklearn.XGBModel.get_params` | دالة |
| `إكس_جي_بوست_سكليرن_XGB_موديل_جلب_بوستير` | `xgboost.sklearn.XGBModel.get_booster` | دالة |
| `إكس_جي_بوست_سكليرن_XGB_موديل_جلب_كسجب_بارامس` | `xgboost.sklearn.XGBModel.get_xgb_params` | دالة |
| `إكس_جي_بوست_سكليرن_XGB_موديل_جلب_نوم_بوستينج_راوندس` | `xgboost.sklearn.XGBModel.get_num_boosting_rounds` | دالة |
| `إكس_جي_بوست_سكليرن_XGB_موديل_حمّل_موديل` | `xgboost.sklearn.XGBModel.load_model` | دالة |
| `إكس_جي_بوست_سكليرن_XGB_موديل_ساف_موديل` | `xgboost.sklearn.XGBModel.save_model` | دالة |
| `إكس_جي_بوست_سكليرن_XGB_موديل_ضبط_بارامس` | `xgboost.sklearn.XGBModel.set_params` | دالة |
| `إكس_جي_بوست_سكليرن_XGB_موديل_ضبط_بريديكت_ريكويست` | `xgboost.sklearn.XGBModel.set_predict_request` | دالة |
| `إكس_جي_بوست_سكليرن_XGB_موديل_ضبط_فيت_ريكويست` | `xgboost.sklearn.XGBModel.set_fit_request` | دالة |
| `إكس_جي_بوست_سكليرن_XGB_موديل_فيت` | `xgboost.sklearn.XGBModel.fit` | دالة |
| `إكس_جي_بوست_سكليرن_XGB_موديل_يفالس_نتيجة` | `xgboost.sklearn.XGBModel.evals_result` | دالة |
| `إكس_جي_بوست_سكليرن_بيك_ريف_كاتيجوريس` | `xgboost.sklearn.pick_ref_categories` | دالة |
| `إكس_جي_بوست_سكليرن_جلب_موديل_كاتيجوريس` | `xgboost.sklearn.get_model_categories` | دالة |
| `إكس_جي_بوست_سكليرن_كسجبوست_موديل_دوك` | `xgboost.sklearn.xgboost_model_doc` | دالة |
| `إكس_جي_بوست_سكليرن_لتر_متري_مزخرف` | `xgboost.sklearn.ltr_metric_decorator` | دالة |
| `إكس_جي_بوست_فيديراتيد_شغّل_فيديراتيد_سيرفير` | `xgboost.federated.run_federated_server` | دالة |
| `إكس_جي_بوست_فيديراتيد_فيديراتيد_تراكير` | `xgboost.federated.FederatedTracker` | دالة |
| `إكس_جي_بوست_كور_D_ماتريكس` | `xgboost.core.DMatrix` | دالة |
| `إكس_جي_بوست_كور_D_ماتريكس_جلب_أساس_مارجين` | `xgboost.core.DMatrix.get_base_margin` | دالة |
| `إكس_جي_بوست_كور_D_ماتريكس_جلب_بيانات` | `xgboost.core.DMatrix.get_data` | دالة |
| `إكس_جي_بوست_كور_D_ماتريكس_جلب_جمّع` | `xgboost.core.DMatrix.get_group` | دالة |
| `إكس_جي_بوست_كور_D_ماتريكس_جلب_عشري_معلومات` | `xgboost.core.DMatrix.get_float_info` | دالة |
| `إكس_جي_بوست_كور_D_ماتريكس_جلب_كاتيجوريس` | `xgboost.core.DMatrix.get_categories` | دالة |
| `إكس_جي_بوست_كور_D_ماتريكس_جلب_كوانتيل_كوت` | `xgboost.core.DMatrix.get_quantile_cut` | دالة |
| `إكس_جي_بوست_كور_D_ماتريكس_جلب_لابيل` | `xgboost.core.DMatrix.get_label` | دالة |
| `إكس_جي_بوست_كور_D_ماتريكس_جلب_ويغت` | `xgboost.core.DMatrix.get_weight` | دالة |
| `إكس_جي_بوست_كور_D_ماتريكس_جلب_وينت_معلومات` | `xgboost.core.DMatrix.get_uint_info` | دالة |
| `إكس_جي_بوست_كور_D_ماتريكس_ساف_بيناري` | `xgboost.core.DMatrix.save_binary` | دالة |
| `إكس_جي_بوست_كور_D_ماتريكس_شريحة` | `xgboost.core.DMatrix.slice` | دالة |
| `إكس_جي_بوست_كور_D_ماتريكس_ضبط_أساس_مارجين` | `xgboost.core.DMatrix.set_base_margin` | دالة |
| `إكس_جي_بوست_كور_D_ماتريكس_ضبط_جمّع` | `xgboost.core.DMatrix.set_group` | دالة |
| `إكس_جي_بوست_كور_D_ماتريكس_ضبط_عشري_معلومات` | `xgboost.core.DMatrix.set_float_info` | دالة |
| `إكس_جي_بوست_كور_D_ماتريكس_ضبط_عشري_معلومات_نبي_2_د` | `xgboost.core.DMatrix.set_float_info_npy2d` | دالة |
| `إكس_جي_بوست_كور_D_ماتريكس_ضبط_لابيل` | `xgboost.core.DMatrix.set_label` | دالة |
| `إكس_جي_بوست_كور_D_ماتريكس_ضبط_معلومات` | `xgboost.core.DMatrix.set_info` | دالة |
| `إكس_جي_بوست_كور_D_ماتريكس_ضبط_ويغت` | `xgboost.core.DMatrix.set_weight` | دالة |
| `إكس_جي_بوست_كور_D_ماتريكس_ضبط_وينت_معلومات` | `xgboost.core.DMatrix.set_uint_info` | دالة |
| `إكس_جي_بوست_كور_D_ماتريكس_نوم_رو` | `xgboost.core.DMatrix.num_row` | دالة |
| `إكس_جي_بوست_كور_D_ماتريكس_نوم_كول` | `xgboost.core.DMatrix.num_col` | دالة |
| `إكس_جي_بوست_كور_D_ماتريكس_نوم_نونميسينج` | `xgboost.core.DMatrix.num_nonmissing` | دالة |
| `إكس_جي_بوست_كور_بوستير` | `xgboost.core.Booster` | دالة |
| `إكس_جي_بوست_كور_بوستير_اتر` | `xgboost.core.Booster.attr` | دالة |
| `إكس_جي_بوست_كور_بوستير_اتريبوتيس` | `xgboost.core.Booster.attributes` | دالة |
| `إكس_جي_بوست_كور_بوستير_انسخ` | `xgboost.core.Booster.copy` | دالة |
| `إكس_جي_بوست_كور_بوستير_بريديكت` | `xgboost.core.Booster.predict` | دالة |
| `إكس_جي_بوست_كور_بوستير_بوست` | `xgboost.core.Booster.boost` | دالة |
| `إكس_جي_بوست_كور_بوستير_تريس_إلى_داتافرام` | `xgboost.core.Booster.trees_to_dataframe` | دالة |
| `إكس_جي_بوست_كور_بوستير_جلب_سكور` | `xgboost.core.Booster.get_score` | دالة |
| `إكس_جي_بوست_كور_بوستير_جلب_فرّغ` | `xgboost.core.Booster.get_dump` | دالة |
| `إكس_جي_بوست_كور_بوستير_جلب_فسكور` | `xgboost.core.Booster.get_fscore` | دالة |
| `إكس_جي_بوست_كور_بوستير_جلب_قسّم_قيمة_هيستوجرام` | `xgboost.core.Booster.get_split_value_histogram` | دالة |
| `إكس_جي_بوست_كور_بوستير_جلب_كاتيجوريس` | `xgboost.core.Booster.get_categories` | دالة |
| `إكس_جي_بوست_كور_بوستير_حدّث` | `xgboost.core.Booster.update` | دالة |
| `إكس_جي_بوست_كور_بوستير_حمّل_إعداد` | `xgboost.core.Booster.load_config` | دالة |
| `إكس_جي_بوست_كور_بوستير_حمّل_موديل` | `xgboost.core.Booster.load_model` | دالة |
| `إكس_جي_بوست_كور_بوستير_ريسيت` | `xgboost.core.Booster.reset` | دالة |
| `إكس_جي_بوست_كور_بوستير_ساف_إعداد` | `xgboost.core.Booster.save_config` | دالة |
| `إكس_جي_بوست_كور_بوستير_ساف_راو` | `xgboost.core.Booster.save_raw` | دالة |
| `إكس_جي_بوست_كور_بوستير_ساف_موديل` | `xgboost.core.Booster.save_model` | دالة |
| `إكس_جي_بوست_كور_بوستير_ضبط_اتر` | `xgboost.core.Booster.set_attr` | دالة |
| `إكس_جي_بوست_كور_بوستير_ضبط_بارام` | `xgboost.core.Booster.set_param` | دالة |
| `إكس_جي_بوست_كور_بوستير_فرّغ_موديل` | `xgboost.core.Booster.dump_model` | دالة |
| `إكس_جي_بوست_كور_بوستير_نوم_بوستيد_راوندس` | `xgboost.core.Booster.num_boosted_rounds` | دالة |
| `إكس_جي_بوست_كور_بوستير_نوم_فيتوريس` | `xgboost.core.Booster.num_features` | دالة |
| `إكس_جي_بوست_كور_بوستير_يفال` | `xgboost.core.Booster.eval` | دالة |
| `إكس_جي_بوست_كور_بوستير_يفال_ضبط` | `xgboost.core.Booster.eval_set` | دالة |
| `إكس_جي_بوست_كور_بوستير_ينبلاك_بريديكت` | `xgboost.core.Booster.inplace_predict` | دالة |
| `إكس_جي_بوست_كور_بويلد_معلومات` | `xgboost.core.build_info` | دالة |
| `إكس_جي_بوست_كور_بيانات_تكرار` | `xgboost.core.DataIter` | دالة |
| `إكس_جي_بوست_كور_بيانات_تكرار_التالي` | `xgboost.core.DataIter.next` | دالة |
| `إكس_جي_بوست_كور_بيانات_تكرار_جلب_كالباكس` | `xgboost.core.DataIter.get_callbacks` | دالة |
| `إكس_جي_بوست_كور_بيانات_تكرار_ريريس` | `xgboost.core.DataIter.reraise` | دالة |
| `إكس_جي_بوست_كور_بيانات_تكرار_ريسيت` | `xgboost.core.DataIter.reset` | دالة |
| `إكس_جي_بوست_كور_ريكوير_كيورد_ارجس` | `xgboost.core.require_keyword_args` | دالة |
| `إكس_جي_بوست_كور_سينجل_باتش_ينتيرنال_تكرار` | `xgboost.core.SingleBatchInternalIter` | دالة |
| `إكس_جي_بوست_كور_سينجل_باتش_ينتيرنال_تكرار_التالي` | `xgboost.core.SingleBatchInternalIter.next` | دالة |
| `إكس_جي_بوست_كور_سينجل_باتش_ينتيرنال_تكرار_ريسيت` | `xgboost.core.SingleBatchInternalIter.reset` | دالة |
| `إكس_جي_بوست_كور_ك_اري` | `xgboost.core.c_array` | دالة |
| `إكس_جي_بوست_كور_كتيبيس_2_بوفير` | `xgboost.core.ctypes2buffer` | دالة |
| `إكس_جي_بوست_كور_كتيبيس_2_نومبي` | `xgboost.core.ctypes2numpy` | دالة |
| `إكس_جي_بوست_كور_كوانتيل_D_ماتريكس` | `xgboost.core.QuantileDMatrix` | دالة |
| `إكس_جي_بوست_كور_يكست_ميم_كوانتيل_D_ماتريكس` | `xgboost.core.ExtMemQuantileDMatrix` | دالة |
| `إكس_جي_بوست_كوليكتيف_إعداد` | `xgboost.collective.Config` | دالة |
| `إكس_جي_بوست_كوليكتيف_إعداد_جلب_كوم_إعداد` | `xgboost.collective.Config.get_comm_config` | دالة |
| `إكس_جي_بوست_كوليكتيف_إعداد_حدّث_وركير_ارجس` | `xgboost.collective.Config.update_worker_args` | دالة |
| `إكس_جي_بوست_كوليكتيف_الريدوك` | `xgboost.collective.allreduce` | دالة |
| `إكس_جي_بوست_كوليكتيف_برودكاست` | `xgboost.collective.broadcast` | دالة |
| `إكس_جي_بوست_كوليكتيف_جلب_بروسيسور_اسم` | `xgboost.collective.get_processor_name` | دالة |
| `إكس_جي_بوست_كوليكتيف_جلب_رانك` | `xgboost.collective.get_rank` | دالة |
| `إكس_جي_بوست_كوليكتيف_جلب_ورلد_حجم` | `xgboost.collective.get_world_size` | دالة |
| `إكس_جي_بوست_كوليكتيف_سيجنال_خطأ` | `xgboost.collective.signal_error` | دالة |
| `إكس_جي_بوست_كوليكتيف_فيناليز` | `xgboost.collective.finalize` | دالة |
| `إكس_جي_بوست_كوليكتيف_كومونيكاتور_برينت` | `xgboost.collective.communicator_print` | دالة |
| `إكس_جي_بوست_كوليكتيف_كومونيكاتور_كونتيكست` | `xgboost.collective.CommunicatorContext` | دالة |
| `إكس_جي_بوست_كوليكتيف_هل_ديستريبوتيد` | `xgboost.collective.is_distributed` | دالة |
| `إكس_جي_بوست_كوليكتيف_وب` | `xgboost.collective.Op` | دالة |
| `إكس_جي_بوست_كوليكتيف_ينيت` | `xgboost.collective.init` | دالة |
| `إكس_جي_بوست_كومبات_بي_نص` | `xgboost.compat.py_str` | دالة |
| `إكس_جي_بوست_كومبات_كسول_يسينستانك` | `xgboost.compat.lazy_isinstance` | دالة |
| `إكس_جي_بوست_كومبات_كونكات` | `xgboost.compat.concat` | دالة |
| `إكس_جي_بوست_كومبات_هل_داتافرام` | `xgboost.compat.is_dataframe` | دالة |
| `إكس_جي_بوست_ليباث_XG_بوست_ليبراري_نوت_فاوند` | `xgboost.libpath.XGBoostLibraryNotFound` | دالة |
| `إكس_جي_بوست_ليباث_جد_ليب_مسار` | `xgboost.libpath.find_lib_path` | دالة |
| `إكس_جي_بوست_ليباث_هل_سفينكس_بويلد` | `xgboost.libpath.is_sphinx_build` | دالة |
| `إكس_جي_بوست_وبجيكتيف_تري_وبجيكتيف` | `xgboost.objective.TreeObjective` | دالة |
| `إكس_جي_بوست_وبجيكتيف_تري_وبجيكتيف_قسّم_جراد` | `xgboost.objective.TreeObjective.split_grad` | دالة |
| `إكس_جي_بوست_وبجيكتيف_وبجيكتيف` | `xgboost.objective.Objective` | دالة |
| `إكس_جي_بوست_ينتيربريت_شاب_قيم` | `xgboost.interpret.shap_values` | دالة |

## الملفات

- `apl-library.json` — إعدادات المكتبة اللي مدير الحزم بيقراها.
- `xgboost_funcs.py` — كود المكتبة.
- `LICENSE` — رخصة PSF-2.0 زي APL وبايثون.

## الرخصة

كود الربط والكلمات العربية هنا ملك APL ومترخّص PSF-2.0، زي APL وبايثون.

المكتبة بتستدعي xgboost، xgboost.callback، xgboost.collective، xgboost.compat، xgboost.config، xgboost.core، xgboost.data، xgboost.federated، xgboost.interpret، xgboost.libpath، xgboost.objective، xgboost.plotting، xgboost.sklearn، xgboost.tracker، xgboost.training، والحقوق هناك لأصحابها وبرخصتهم الأصلية. الملف ده مجرد واجهة عربية حواليها.
